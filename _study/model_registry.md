# MLflow Model Registry

## 1. 概念（1行サマリー + 設計思想）

Model Registry は **RegisteredModel（名前付きモデル）と ModelVersion（バージョン管理）** を中心に、
ステージ遷移・エイリアス・タグによってモデルのライフサイクルを管理する。
Tracking Store と独立した Store 抽象化を持ち、ファイル / SQLAlchemy / REST の各バックエンドに対応する。

---

## 2. 全体処理フロー

### 2-1. コンポーネント構成

```mermaid
graph TD
    U["mlflow.register_model()"] --> F["fluent.py<br/>_register_model()"]
    F --> C["MlflowClient<br/>_create_model_version()"]
    C --> RC["ModelRegistryClient<br/>_model_registry/client.py"]
    RC --> S["AbstractStore<br/>store/model_registry/abstract_store.py"]
    S --> SS["SQLAlchemyStore<br/>sqlalchemy_store.py"]
    S --> FS["FileStore<br/>file_store.py"]
    S --> RS["RestStore<br/>rest_store.py"]
```

### 2-2. `mlflow.register_model()` から Store 保存まで

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant F as fluent.py
    participant C as MlflowClient
    participant RC as ModelRegistryClient
    participant S as Store

    U->>F: mlflow.register_model(model_uri, name)
    F->>C: create_registered_model(name)
    Note over C,S: 既存なら RESOURCE_ALREADY_EXISTS を無視
    F->>F: URI パース（runs:/ / models:/）
    F->>C: _create_model_version(name, source, run_id, ...)
    C->>RC: create_model_version(name, source, ...)
    RC->>RC: タグを ModelVersionTag に変換
    RC->>S: store.create_model_version(...)
    S->>S: 最大 version + 1 で新 version を計算
    S->>S: ModelVersion レコード作成・保存
    S-->>RC: ModelVersion entity
    RC->>S: _await_model_version_creation()
    Note over S: status=READY になるまでポーリング
    S-->>U: ModelVersion (status=READY)
```

### 2-3. ステージ遷移フロー

```mermaid
stateDiagram-v2
    [*] --> None : create_model_version()
    None --> Staging : transition_model_version_stage()
    None --> Production : transition_model_version_stage()
    None --> Archived : transition_model_version_stage()
    Staging --> Production : (archive_existing=True で旧 Production を Archived)
    Production --> Staging
    Staging --> Archived
    Production --> Archived
    Archived --> Staging
    Archived --> Production
```

---

## 3. 実装詳細

### 3-1. Fluent API (`mlflow/tracking/_model_registry/fluent.py`)

**`mlflow.register_model()` (fluent.py:67):**

```python
def register_model(
    model_uri,                              # runs:/<run_id>/path or models:/<model_id>
    name,                                   # RegisteredModel 名
    await_registration_for=300,            # 作成完了待機秒数（デフォルト5分）
    tags=None,                              # ModelVersion タグ
    env_pack=None,                          # Databricks Model Serving 最適化
) -> ModelVersion
```

**`_register_model()` (fluent.py:157) の主な処理:**

1. `client.create_registered_model(name)` — 既存なら `RESOURCE_ALREADY_EXISTS` を無視
2. URI パース
   - `runs:/<run_id>/<path>` → MLmodel ファイルを確認 → `models:/<model_id>` に変換
   - `models:/<model_id>` → そのまま使用
3. `env_pack` があれば Databricks Model Serving 向けに環境をパック
4. `client._create_model_version(...)` を呼び出し

### 3-2. MlflowClient 側の Model Registry API (`mlflow/tracking/client.py`)

| メソッド                           | 行   | 説明                                       |
| ---------------------------------- | ---- | ------------------------------------------ |
| `_get_registry_client()`           | 274  | ModelRegistryClient を遅延初期化           |
| `create_registered_model()`        | —    | RegisteredModel 作成                       |
| `_create_model_version()`          | 4489 | 内部: Databricks コピー + Store 呼び出し   |
| `create_model_version()`           | 4564 | 公開 API（`_create_model_version` に委譲） |
| `transition_model_version_stage()` | —    | ステージ遷移                               |
| `set_registered_model_alias()`     | —    | Alias 設定                                 |
| `get_model_version_by_alias()`     | —    | Alias から ModelVersion 取得               |

### 3-3. ModelRegistryClient (`mlflow/tracking/_model_registry/client.py`)

**`create_model_version()` の主な処理:**

```python
# tags を ModelVersionTag エンティティに変換
tags = [ModelVersionTag(key, str(value)) for key, value in tags.items()]

# Store が local_model_path を受け付けるか確認（後方互換）
arg_names = _get_arg_names(self.store.create_model_version)
mv = self.store.create_model_version(..., local_model_path=local_model_path)

# 作成完了を待機
if await_creation_for > 0:
    self.store._await_model_version_creation(mv, await_creation_for)
```

### 3-4. AbstractStore (`mlflow/store/model_registry/abstract_store.py`)

**ファイル:** 1312 行

**RegisteredModel CRUD:**

| メソッド                     | 行  | 説明                               |
| ---------------------------- | --- | ---------------------------------- |
| `create_registered_model()`  | 97  | 新規 RegisteredModel 作成          |
| `update_registered_model()`  | 115 | 説明・Deployment Job ID 更新       |
| `rename_registered_model()`  | 129 | 名前変更                           |
| `delete_registered_model()`  | 142 | 削除                               |
| `search_registered_models()` | 155 | フィルタ・ソート・ページネーション |
| `get_registered_model()`     | 176 | 名前で取得                         |
| `get_latest_versions()`      | 188 | ステージごとの最新版               |

**ModelVersion CRUD:**

| メソッド                           | 行  | 説明                      |
| ---------------------------------- | --- | ------------------------- |
| `create_model_version()`           | 231 | 新規 ModelVersion 作成    |
| `update_model_version()`           | 269 | 説明更新                  |
| `transition_model_version_stage()` | 283 | ステージ遷移              |
| `delete_model_version()`           | 302 | 削除                      |
| `get_model_version()`              | 315 | 名前+バージョンで取得     |
| `get_model_version_download_uri()` | 328 | アーティファクト URI 取得 |
| `search_model_versions()`          | 343 | 検索                      |

**Alias CRUD:**

| メソッド                          | 行  | 説明                           |
| --------------------------------- | --- | ------------------------------ |
| `set_registered_model_alias()`    | 395 | Alias を ModelVersion に紐付け |
| `delete_registered_model_alias()` | 409 | Alias 削除                     |
| `get_model_version_by_alias()`    | 422 | Alias → ModelVersion 取得      |

**Await:**

| メソッド                          | 行  | 説明                                                       |
| --------------------------------- | --- | ---------------------------------------------------------- |
| `_await_model_version_creation()` | 481 | status=READY までポーリング（デフォルト 300 秒・3 秒間隔） |

**Prompt 拡張（abstract_store.py:519〜）:** Prompt / PromptVersion も同じ Store に共存。
RegisteredModel の `IS_PROMPT_TAG_KEY` タグで区別。

### 3-5. SQLAlchemy Store (`mlflow/store/model_registry/sqlalchemy_store.py`)

**ファイル:** 1713 行

**`create_model_version()` (912行) のリトライループ:**

```
1. source URI の解決（models:/ URI → artifact_location 取得）
2. リトライループ（CREATE_MODEL_VERSION_RETRIES 回）
   ├─ ManagedSessionMaker() でセッション開始
   ├─ max(version) + 1 で次の version 番号を計算
   ├─ SqlModelVersion オブジェクト作成
   ├─ session.flush() で INSERT
   ├─ IntegrityError → リトライ（並列作成の衝突対策）
   └─ 成功 → _populate_model_version_aliases() → 返却
```

**`transition_model_version_stage()` (1118行):**

```python
with self.ManagedSessionMaker() as session:
    if archive_existing_versions:
        # 同じステージの他 version を STAGE_ARCHIVED に
        model_versions = session.query(...同じ stage、違う version...).all()
        for mv in model_versions:
            mv.current_stage = STAGE_ARCHIVED

    # 対象 version を更新
    sql_model_version.current_stage = get_canonical_stage(stage)
    # RegisteredModel の last_updated_time も更新
```

**`set_registered_model_alias()` (1432行):**

```python
# session.merge() = PK が同じなら UPDATE、なければ INSERT
session.merge(SqlRegisteredModelAlias(name=name, alias=alias, version=version))
```

**DB スキーマ (`dbmodels/models.py`):**

```sql
-- registered_models
PK: (workspace, name)
columns: description, creation_time, last_updated_time

-- model_versions
PK: (workspace, name, version)
FK: (workspace, name) → registered_models (CASCADE UPDATE)
columns: current_stage, source, storage_location, run_id, status, description

-- registered_model_aliases
PK: (workspace, name, alias)
FK: (workspace, name) → registered_models (CASCADE DELETE)
columns: version

-- registered_model_tags / model_version_tags
```

### 3-6. File Store (`mlflow/store/model_registry/file_store.py`)

**ファイル:** 1112 行

**ディレクトリ構造:**

```
<registry_root>/
└─ <model_name>/
   ├─ meta.yaml           ← RegisteredModel メタデータ
   ├─ tags/
   │  └─ <tag_key>        ← タグ値（ファイル内容）
   ├─ aliases/
   │  └─ <alias_name>     ← 指す version 番号（ファイル内容）
   └─ <version>/
      ├─ meta.yaml        ← ModelVersion メタデータ
      └─ tags/
         └─ <tag_key>
```

### 3-7. エンティティ定義

**`RegisteredModel` (`mlflow/entities/model_registry/registered_model.py`):**

```
name                    ← モデル名（一意）
creation_timestamp      ← 作成日時（ms）
last_updated_timestamp  ← 最終更新日時（ms）
description             ← 説明
latest_versions         ← ステージごとの最新 ModelVersion リスト
tags                    ← RegisteredModelTag リスト
aliases                 ← RegisteredModelAlias リスト
```

**`ModelVersion` (`mlflow/entities/model_registry/model_version.py`):**

```
name                    ← RegisteredModel 名
version                 ← バージョン番号（整数）
creation_timestamp      ← 作成日時（ms）
last_updated_timestamp  ← 最終更新日時（ms）
description             ← 説明
user_id                 ← 作成ユーザー
current_stage           ← None / Staging / Production / Archived
source                  ← アーティファクト URI
run_id                  ← 元 Run ID
run_link                ← 元 Run への Web URL
status                  ← PENDING_REGISTRATION / FAILED_REGISTRATION / READY
status_message          ← ステータス詳細
tags                    ← ModelVersionTag リスト
aliases                 ← このバージョンを指す Alias 名リスト
```

**ステージ定数 (`model_version_stages.py`):**

| 定数               | 値             | 説明             |
| ------------------ | -------------- | ---------------- |
| `STAGE_NONE`       | `"None"`       | 初期状態         |
| `STAGE_STAGING`    | `"Staging"`    | ステージング環境 |
| `STAGE_PRODUCTION` | `"Production"` | 本番環境         |
| `STAGE_ARCHIVED`   | `"Archived"`   | 非推奨・旧版     |

**ステータス定数 (`model_version_status.py`):**

| 定数                   | 説明                 |
| ---------------------- | -------------------- |
| `PENDING_REGISTRATION` | 作成中（async 登録） |
| `FAILED_REGISTRATION`  | 作成失敗             |
| `READY`                | 利用可能             |

---

## 4. 設計の Why

### なぜ Tracking Store と別の Store 抽象化か

Tracking（実験・メトリクス）とモデル管理は関心事が異なり、異なるバックエンドに向けることが多い。
例: MLflow Tracking は PostgreSQL、Model Registry は Databricks Unity Catalog、といった構成が可能。
`MlflowClient(tracking_uri=..., registry_uri=...)` で独立して指定できる。

### なぜ version 採番にリトライループか

並列で `create_model_version()` を呼ぶと `max(version) + 1` が衝突し、
PK 制約違反 (IntegrityError) が発生する。3 回リトライすることで並列登録を安全に処理する。

### なぜ Alias があるか

数値バージョン (`v3`) の代わりに `champion`・`challenger` などの意味のある名前でモデルを参照できる。
CI/CD パイプラインでバージョン番号をハードコードせず、エイリアスを切り替えるだけでデプロイ先を変更できる。

### なぜ `archive_existing_versions=True` オプションか

同じステージ（Production）に複数バージョンが共存すると混乱を招くため、
遷移時に旧バージョンを自動的に Archived に落とすオプションを用意している。

### なぜ Prompt も同じ Store に共存するか

Prompt は `RegisteredModel` に `IS_PROMPT_TAG_KEY` タグを付けることで区別する。
モデルとプロンプトが同じバージョン管理・エイリアス機能を共有でき、コードの重複を避けられる。

---

## 5. 障害・エラーハンドリング観点

### よくあるエラー

| 状況                              | 例外                                                                      |
| --------------------------------- | ------------------------------------------------------------------------- |
| 同名 RegisteredModel が存在       | `MlflowException` (RESOURCE_ALREADY_EXISTS) → `register_model()` では無視 |
| 存在しないモデルに version 作成   | `MlflowException` (RESOURCE_DOES_NOT_EXIST)                               |
| 予約エイリアス名 (`latest`)       | `MlflowException`                                                         |
| status=READY にならずタイムアウト | `TimeoutError`（`_await_model_version_creation` 300 秒）                  |
| version 番号の並列衝突            | `IntegrityError` → 自動リトライ（最大 3 回）                              |

### ステージ遷移の制約

- `archive_existing_versions=True` 指定時に `STAGE_NONE` または `STAGE_ARCHIVED` への遷移は不可（意味がないため）
- `STAGE_ARCHIVED` への遷移は archiving 対象外

### ワークスペース対応

- SQLAlchemy Store では全テーブルの PK に `workspace` が含まれる
- `_get_workspace_clauses()` で自動フィルタリング
- シングルテナント環境でもワークスペース列を削除してはいけない（CLAUDE.md 指示）

---

## 関連ファイル

- `mlflow/tracking/_model_registry/fluent.py` — `register_model()` fluent API
- `mlflow/tracking/_model_registry/client.py` — `ModelRegistryClient`
- `mlflow/tracking/client.py` — `MlflowClient` の Model Registry 公開 API
- `mlflow/store/model_registry/abstract_store.py` — 抽象インターフェース（1312行）
- `mlflow/store/model_registry/sqlalchemy_store.py` — SQL 実装（1713行）
- `mlflow/store/model_registry/file_store.py` — ファイル実装（1112行）
- `mlflow/store/model_registry/rest_store.py` — REST 実装
- `mlflow/store/model_registry/dbmodels/models.py` — SQLAlchemy ORM モデル
- `mlflow/entities/model_registry/registered_model.py` — RegisteredModel エンティティ
- `mlflow/entities/model_registry/model_version.py` — ModelVersion エンティティ
- `mlflow/entities/model_registry/model_version_stages.py` — ステージ定数
- `mlflow/entities/model_registry/registered_model_alias.py` — Alias エンティティ
