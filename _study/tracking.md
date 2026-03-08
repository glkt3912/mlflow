# MLflow Tracking レイヤー

## 1. 概念（1行サマリー + 設計思想）

Tracking は「実験の何をいつ記録したか」を管理する MLflow の中核で、
**Fluent API → Client → Store** の3層構造により、ローカルファイルから分散 DB・リモートサーバーまで
同一コードで扱えるようになっている。

---

## 2. 全体処理フロー

### 2-1. レイヤー構成

```mermaid
graph TD
    A[ユーザーコード<br/>mlflow.log_metric] --> B[Fluent API<br/>fluent.py]
    B --> C[MlflowClient<br/>tracking/client.py]
    C --> D[TrackingServiceClient<br/>_tracking_service/client.py]
    D --> E[AbstractStore<br/>store/tracking/abstract_store.py]
    E --> F1[FileStore<br/>ローカルファイル]
    E --> F2[SQLAlchemyStore<br/>SQLite / PostgreSQL]
    E --> F3[RestStore<br/>MLflow Tracking Server]
    E --> F4[DatabricksRestStore<br/>Databricks]
```

### 2-2. `mlflow.log_metric()` 呼び出しフロー

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant F as fluent.py
    participant C as MlflowClient
    participant T as TrackingServiceClient
    participant S as Store

    U->>F: mlflow.log_metric(key, value, step)
    F->>F: _get_or_start_run()
    F->>C: log_metric(run_id, key, value, ...)
    C->>T: log_metric(run_id, key, value, ...)
    T->>T: Metric(key, value, timestamp, step)
    T->>S: log_batch([metric])
    S-->>U: (完了 or RunOperations)
```

### 2-3. `mlflow.start_run()` 呼び出しフロー

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant F as fluent.py
    participant CR as ContextRegistry
    participant C as MlflowClient
    participant S as Store

    U->>F: start_run(experiment_id, tags)
    F->>F: 実験存在確認・ネスト検証
    F->>CR: resolve_tags()
    CR->>CR: GitRunContext.in_context()?
    CR->>CR: DatabricksNotebookRunContext.in_context()?
    CR-->>F: マージ済みタグ
    F->>C: create_run(experiment_id, tags=merged_tags)
    C->>S: create_run(...)
    S-->>F: Run オブジェクト
    F->>F: _active_run_stack に push
    F-->>U: ActiveRun (コンテキストマネージャー)
```

---

## 3. 実装詳細

### 3-1. Fluent API (`mlflow/tracking/fluent.py`)

ユーザーが直接呼ぶ `mlflow.*` 関数群。スレッドローカルな状態を管理する。

**モジュールレベルの状態変数:**

- `_active_run_stack` (ThreadLocalVariable) — アクティブな Run のスタック（ネスト対応）
- `_last_active_run_id` (ThreadLocalVariable) — 最後にアクティブだった Run ID
- `_active_experiment_id` (global) — アクティブな実験 ID

**主要関数:**

| 関数               | 行   | 役割                                            |
| ------------------ | ---- | ----------------------------------------------- |
| `set_experiment()` | 137  | 実験を名前/IDで有効化（なければ作成）           |
| `start_run()`      | 325  | Run 開始・コンテキストタグ自動付与              |
| `end_run()`        | 594  | Run 終了・ステータス設定（FINISHED/FAILED）     |
| `active_run()`     | 647  | 現在のアクティブ Run を返す（スレッドローカル） |
| `log_param()`      | 825  | パラメータをアクティブ Run に記録               |
| `log_metric()`     | 1011 | メトリクスを記録（dataset/model 関連付け対応）  |
| `log_metrics()`    | 1167 | 複数メトリクスを一括記録                        |
| `set_tag()`        | 945  | タグを設定                                      |
| `set_tags()`       | 1458 | 複数タグを一括設定                              |

**`start_run()` の重要なロジック (fluent.py:325):**

1. 実験が ACTIVE 状態かチェック
2. ネストの場合のみ既存アクティブ Run を許容
3. `MLFLOW_RUN_ID` 環境変数があれば既存 Run を再開
4. `context_registry.resolve_tags()` で環境タグを自動付与
5. `MlflowClient().create_run()` で Run 作成
6. `_active_run_stack` に push して `ActiveRun` を返す

### 3-2. MlflowClient (`mlflow/tracking/client.py`)

公開 API の主クラス。3つの内部クライアントへの委譲を管理する。

**クラス定義:** client.py:214

**初期化 (client.py:227):**

```python
MlflowClient(
    tracking_uri=None,      # file:///... / http://... / databricks
    registry_uri=None,      # モデルレジストリ URI
    workspace_store_uri=None
)
```

- `_tracking_client: TrackingServiceClient` — 常に初期化
- `_registry_client` — 遅延初期化（`_get_registry_client()` client.py:274）
- `_workspace_client` — 遅延初期化（`_get_workspace_client()` client.py:311）

**主要メソッド:**

| メソッド               | 行   | 役割                                                     |
| ---------------------- | ---- | -------------------------------------------------------- |
| `get_run()`            | 391  | Run とそのメタデータ・パラメータ・タグ・メトリクスを取得 |
| `create_run()`         | 548  | タグ/名前付きで新 Run を作成                             |
| `get_parent_run()`     | 437  | `MLFLOW_PARENT_RUN_ID` タグで親 Run を取得               |
| `log_metric()`         | 2225 | メトリクス記録（dataset/model 関連付けオプション）       |
| `log_param()`          | 2331 | パラメータ記録                                           |
| `set_tag()`            | 2464 | タグ設定（async モード対応）                             |
| `delete_tag()`         | 2523 | タグ削除                                                 |
| `set_experiment_tag()` | 2403 | 実験レベルのタグ設定                                     |

### 3-3. TrackingServiceClient (`mlflow/tracking/_tracking_service/client.py`)

Store への直接インターフェース。バッチ処理と非同期対応を担当。

**クラス定義:** \_tracking_service/client.py:84

| メソッド           | 行  | 役割                                                 |
| ------------------ | --- | ---------------------------------------------------- |
| `store` (property) | 101 | URI から Store を遅延解決                            |
| `create_run()`     | 160 | タグを `RunTag` エンティティに変換して Store へ      |
| `log_metric()`     | 336 | `Metric` エンティティを作成し `log_batch` 経由で記録 |
| `log_param()`      | 393 | `Param` エンティティを作成し記録                     |
| `log_batch()`      | 508 | バッチ上限でチャンク分割して Store へ送信            |
| `log_inputs()`     | 597 | dataset / model 入力を記録                           |

**バッチ制限:**

- `MAX_METRICS_PER_BATCH` — メトリクスのバッチ上限
- `MAX_PARAMS_TAGS_PER_BATCH` — パラメータ/タグのバッチ上限

### 3-4. AbstractStore (`mlflow/store/tracking/abstract_store.py`)

Store 抽象基底クラス。全バックエンドが実装すべきインターフェースを定義。

**クラス定義:** abstract_store.py:54

**実験 CRUD:**

| メソッド               | 行  | 説明                                           |
| ---------------------- | --- | ---------------------------------------------- |
| `search_experiments()` | 75  | フィルタ・ソート・ページネーション付き実験検索 |
| `create_experiment()`  | 141 | 新規実験作成                                   |
| `get_experiment()`     | 157 | ID で実験取得                                  |
| `delete_experiment()`  | 181 | ソフトデリート                                 |
| `restore_experiment()` | 191 | 削除済み実験の復元                             |

**Run CRUD:**

| メソッド               | 行  | 説明                                           |
| ---------------------- | --- | ---------------------------------------------- |
| `get_run()`            | 210 | Run と全メタデータ取得                         |
| `create_run()`         | 238 | タグ付きで Run 作成                            |
| `delete_run()`         | 255 | ソフトデリート                                 |
| `get_metric_history()` | 780 | メトリクス値の履歴取得（ページネーション対応） |

**ロギングメソッド（abstract_store.py:700〜）:**

```
log_metric()       → 701  : log_batch() のラッパー（単一メトリクス）
log_metric_async() → 711  : 非同期版
log_param()        → 721  : log_batch() のラッパー（単一パラメータ）
log_param_async()  → 731  : 非同期版
set_tag()          → 759  : log_batch() のラッパー（単一タグ）
set_tag_async()    → 769  : 非同期版
log_batch()        → 689  : サブクラス実装必須（abstract）
```

**具体的な Store 実装:**

- `FileStore` — `mlflow/store/tracking/file_store.py`（ローカルファイル）
- `SQLAlchemyStore` — `mlflow/store/tracking/sqlalchemy_store.py`（RDB）
- `RestStore` — `mlflow/store/tracking/rest_store.py`（HTTP/HTTPS）
- `DatabricksRestStore` — Databricks 専用 REST

### 3-5. Context Registry（自動タグ付け）

Run 作成時に実行環境を自動検出してタグを付与する仕組み。

**ファイル:** `mlflow/tracking/context/registry.py`

**Abstract Base (`abstract_context.py`):**

```python
class RunContextProvider(ABC):
    @abstractmethod
    def in_context(self) -> bool: ...   # この環境で動いているか検出
    @abstractmethod
    def tags(self) -> dict: ...          # 環境固有タグを返す
```

**登録済みプロバイダー:**

| プロバイダー                   | 検出条件                  | 付与されるタグ例                                                  |
| ------------------------------ | ------------------------- | ----------------------------------------------------------------- |
| `DefaultRunContext`            | 常時                      | `mlflow.source.name`, `mlflow.source.type`                        |
| `GitRunContext`                | git commit が存在         | `mlflow.gitCommit`                                                |
| `JupyterNotebookRunContext`    | Jupyter カーネル検出      | ノートブックメタデータ                                            |
| `DatabricksNotebookRunContext` | Databricks ノートブック内 | `mlflow.databricksNotebookId`, `mlflow.databricksWorkspaceUrl` 等 |
| `DatabricksJobRunContext`      | Databricks ジョブ内       | ジョブメタデータ                                                  |
| `SystemEnvironmentContext`     | 環境変数が存在            | システムタグ                                                      |

**解決フロー (`resolve_tags`, registry.py:68):**

```python
def resolve_tags(tags=None):
    all_tags = {}
    for provider in _run_context_provider_registry:
        if provider.in_context():
            all_tags.update(provider.tags())  # 各プロバイダーのタグをマージ
    if tags:
        all_tags.update(tags)  # ユーザー指定タグが最優先
    return all_tags
```

---

## 4. 設計の Why

### なぜ3層構造（Fluent → Client → Store）か

| 層                    | 責務                                                                 |
| --------------------- | -------------------------------------------------------------------- |
| Fluent API            | スレッドローカル状態管理・アクティブ Run の文脈注入                  |
| MlflowClient          | 公開 API の安定化・複数サービス（tracking/registry/workspace）の統合 |
| TrackingServiceClient | バッチ処理・非同期化・Store の URI 解決                              |
| Store                 | バックエンド差分の吸収                                               |

各層を分離することで、`with mlflow.start_run():` のような便利 API と、
`MlflowClient` による明示的な制御の両方を、同じ Store 実装で提供できる。

### なぜ `log_batch()` を基底にするか

- ネットワークラウンドトリップを削減（特に RestStore で有効）
- `log_metric()` / `log_param()` / `set_tag()` は全て `log_batch()` の薄いラッパー
- バックエンドごとに個別最適化（SQL の BULK INSERT 等）が可能

### なぜ Context Provider がプラグイン形式か

環境（ローカル / Jupyter / Databricks / カスタム CI）ごとの検出ロジックを
コアコードに混入させず、エントリーポイント経由でサードパーティ拡張も許容するため。

### なぜ非同期ロギングがオプションか

機械学習の学習ループでは毎ステップ記録するため、同期 IO がボトルネックになりやすい。
`synchronous=False` で `RunOperations`（Future 的なオブジェクト）を返し、
`result.wait()` で完了を待てる設計にすることで、学習速度を犠牲にしない。

---

## 5. 障害・エラーハンドリング観点

### 実行時に起きうる主な例外

| 状況                                | 例外/挙動                                   |
| ----------------------------------- | ------------------------------------------- |
| 存在しない実験 ID を指定            | `MlflowException` (RESOURCE_DOES_NOT_EXIST) |
| DELETED 状態の実験で Run 作成       | `MlflowException`                           |
| ネスト Run なしに二重 `start_run()` | `Exception` (要 `nested=True`)              |
| バッチサイズ超過                    | TrackingServiceClient が自動チャンク分割    |
| Store 接続失敗（RestStore）         | `requests.exceptions.ConnectionError` 等    |

### 非同期ロギング時の注意

- `synchronous=False` は `RunOperations` を返すが、プロセス終了前に `wait()` を呼ばないと
  未送信データが失われる可能性がある
- `mlflow.end_run()` 内でフラッシュ処理が走るため、通常は `with` 文を使えば安全

### SQLAlchemyStore のワークスペース対応

- `workspace_id` を持つテーブルが存在するため、シングルテナントの変更でも
  ワークスペース分岐パスを削除してはいけない（CLAUDE.md 指示）
- 関連テスト: `tests/store/tracking/test_sqlalchemy_store_workspace.py`

---

## 6. 主要タグ一覧

| タグキー                        | 付与タイミング             | 内容                        |
| ------------------------------- | -------------------------- | --------------------------- |
| `mlflow.source.name`            | `start_run()`              | スクリプト名/ノートブック名 |
| `mlflow.source.type`            | `start_run()`              | SCRIPT / NOTEBOOK / JOB     |
| `mlflow.parentRunId`            | `start_run(nested=True)`   | 親 Run ID                   |
| `mlflow.runName`                | `start_run(run_name=...)`  | Run の表示名                |
| `mlflow.gitCommit`              | `start_run()` (git 環境)   | Git コミットハッシュ        |
| `mlflow.note.content`           | `set_tag()`                | Run の説明文                |
| `mlflow.databricksNotebookId`   | `start_run()` (Databricks) | ノートブック ID             |
| `mlflow.databricksWorkspaceUrl` | `start_run()` (Databricks) | ワークスペース URL          |

---

## 関連ファイル

- `mlflow/tracking/fluent.py` — Fluent API 本体
- `mlflow/tracking/client.py` — MlflowClient
- `mlflow/tracking/_tracking_service/client.py` — TrackingServiceClient
- `mlflow/store/tracking/abstract_store.py` — Store 抽象基底
- `mlflow/store/tracking/file_store.py` — ファイルバックエンド
- `mlflow/store/tracking/sqlalchemy_store.py` — SQL バックエンド
- `mlflow/store/tracking/rest_store.py` — REST バックエンド
- `mlflow/tracking/context/registry.py` — コンテキストプロバイダー登録
- `mlflow/tracking/context/abstract_context.py` — プロバイダー基底クラス
