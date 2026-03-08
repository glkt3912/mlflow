# MLflow SQLAlchemy Tracking Store

## 1. 概念（1行サマリー + 設計思想）

SQLAlchemy Tracking Store は **MySQL / PostgreSQL / SQLite / MSSQL を統一 API で扱う**
Tracking Store の主要実装で、Alembic マイグレーション・ページネーション・ワークスペース分離・
並行処理対応を備えたエンタープライズ向けバックエンド。

---

## 2. 全体処理フロー

### 2-1. クラス継承構造

```mermaid
graph TD
    A["AbstractStore"] --> B["SqlAlchemyStore<br/>sqlalchemy_store.py:241"]
    C["WorkspaceAwareMixin"] --> D["WorkspaceAwareSqlAlchemyStore<br/>sqlalchemy_workspace_store.py"]
    B --> D
```

### 2-2. DB テーブル ER 図

```mermaid
erDiagram
    experiments ||--o{ runs : contains
    experiments ||--o{ experiment_tags : has
    experiments ||--o{ datasets : contains
    experiments ||--o{ trace_info : contains

    runs ||--o{ tags : has
    runs ||--o{ params : has
    runs ||--o{ metrics : "history"
    runs ||--o{ latest_metrics : "latest only"
    runs ||--o{ inputs : "destination"

    datasets ||--o{ inputs : "source"
    inputs ||--o{ input_tags : has

    trace_info ||--o{ spans : has
    trace_info ||--o{ trace_tags : has
    spans ||--o{ span_metrics : has
```

### 2-3. `log_batch()` シーケンス

```mermaid
sequenceDiagram
    participant C as 呼び出し元
    participant S as SqlAlchemyStore
    participant DB as Database

    C->>S: log_batch(run_id, metrics, params, tags)
    S->>S: バリデーション (_validate_batch_log_data 等)
    S->>DB: ManagedSessionMaker() 開始
    S->>DB: _get_run() + _check_run_is_active()
    S->>DB: _log_params() → INSERT params（重複スキップ）
    S->>DB: _log_metrics() → INSERT metrics + UPDATE latest_metrics
    S->>DB: _set_tags() → INSERT/UPDATE tags（IntegrityError 時リトライ）
    DB-->>S: COMMIT
    S-->>C: 完了
```

### 2-4. `search_runs()` クエリ構築フロー

```mermaid
flowchart TD
    A["_search_runs(filter_string, order_by, page_token)"] --> B["filter 式パース\nSearchUtils.parse_search_filter()"]
    B --> C["ORDER BY 解析\n_get_orderby_clauses()"]
    C --> D["SELECT SqlRun 文 構築"]
    D --> E{"フィルター種別"}
    E -->|"属性\n(status, start_time 等)"| F["attribute_filters\n→ WHERE 句"]
    E -->|"metrics/params/tags"| G["non_attribute_filters\n→ INNER JOIN subquery"]
    E -->|"datasets"| H["dataset_filters\n→ INNER JOIN subquery"]
    F --> I["ORDER BY 追加\n(CASE WHEN で NULL/NaN を末尾)"]
    G --> I
    H --> I
    I --> J["OFFSET / LIMIT (max_results+1)"]
    J --> K["クエリ実行"]
    K --> L["to_mlflow_entity() 変換"]
    L --> M["_get_run_inputs() / _get_model_outputs_bulk() 追加"]
    M --> N["next_page_token 生成"]
```

---

## 3. 実装詳細

### 3-1. クラス定義・初期化 (`sqlalchemy_store.py:241`)

```python
class SqlAlchemyStore(SqlAlchemyGatewayStoreMixin, AbstractStore):
```

**`__init__()` (283行) の主な処理:**

1. `_get_or_create_engine(db_uri)` — エンジンをクラス変数 `_engine_map` にキャッシュ（スレッドセーフ）
2. `_all_tables_exist()` でテーブル確認 → 存在しなければ `_initialize_tables()` でマイグレーション実行
3. `sessionmaker(bind=engine)` → `_get_managed_session_maker()` で DB 方言別の `ManagedSessionMaker` 生成
4. スキーマ検証 → `_initialize_store_state()` 呼び出し

**サポート DB:**

| DB         | 方言名       | 特記事項                               |
| ---------- | ------------ | -------------------------------------- |
| SQLite     | `sqlite`     | デフォルト・開発用                     |
| PostgreSQL | `postgresql` | 本番推奨                               |
| MySQL      | `mysql`      | `NO_AUTO_VALUE_ON_ZERO` セッション設定 |
| MSSQL      | `mssql`      | `IDENTITY INSERT` 制御が必要           |

### 3-2. セッション管理（ManagedSessionMaker）

```python
with self.ManagedSessionMaker() as session:
    # ... DB 操作 ...
    # ブロックを抜けると自動 COMMIT or ROLLBACK
```

- DB 方言に応じた設定（MySQL は自動コミット回避設定など）
- 例外発生時は自動 ROLLBACK

### 3-3. ORM テーブル定義 (`dbmodels/models.py`)

**experiments テーブル:**

```
PK: experiment_id (Integer, autoincrement)
Unique: (workspace, name)
columns: artifact_location, lifecycle_stage, creation_time, last_update_time, workspace
```

**runs テーブル:**

```
PK: run_uuid (String 32)
FK: experiment_id → experiments
columns: name, source_type, source_name, user_id, status, start_time, end_time,
         deleted_time, lifecycle_stage, artifact_uri
```

**metrics テーブル（全履歴）:**

```
PK: (key, timestamp, step, run_uuid, value, is_nan)
FK: run_uuid → runs
Index: index_metrics_run_uuid
columns: key (String 250), value (Float 53bit), timestamp, step, is_nan (Boolean)
```

**latest_metrics テーブル（最新値のみ）:**

```
PK: (key, run_uuid)
FK: run_uuid → runs
columns: key, value, timestamp, step, is_nan
※ search_runs の ORDER BY / フィルターで使用
```

**params / tags テーブル:**

```
PK: (key, run_uuid)
value: String 8000（初期は 250、後のマイグレーションで拡大）
```

**trace_info テーブル:**

```
PK: request_id (String 50)
FK: experiment_id → experiments
columns: timestamp_ms, execution_time_ms, status, request_preview, response_preview
```

**spans テーブル:**

```
PK: (trace_id, span_id)
FK: trace_id → trace_info
columns: name, parent_span_id, start_time_ns, end_time_ns, attributes (JSON), events (JSON)
```

**inputs テーブル（Dataset-Run 関連）:**

```
PK: (source_type, source_id, destination_type, destination_id)
columns: input_uuid, step
※ Dataset → Run の参照を表現
```

### 3-4. `log_batch()` 実装 (1817行)

```python
def log_batch(self, run_id, metrics, params, tags):
    _validate_run_id(run_id)
    metrics, params, tags = _validate_batch_log_data(metrics, params, tags)
    _validate_batch_log_limits(metrics, params, tags)
    _validate_param_keys_unique(params)

    with self.ManagedSessionMaker() as session:
        run = self._get_run(run_uuid=run_id, session=session)
        self._check_run_is_active(run)
        self._log_params(run_id, params)
        self._log_metrics(run_id, metrics)
        self._set_tags(run_id, tags)
```

**`_log_metrics()` (1025行) の重複処理:**

```
1. metrics を SqlMetric オブジェクトに変換（重複 set で dedup）
2. session.add_all(metric_instances) → session.commit()
3. IntegrityError（同一 PK）が発生した場合:
   ├─ session.rollback()
   ├─ 既存 metrics を 100 個単位で取得して差分を計算
   └─ 衝突していないものだけ再 INSERT
4. _update_latest_metrics_if_necessary() で latest_metrics も更新
```

**NaN 処理:**

```python
def sanitize_metric_value(self, value):
    if math.isnan(value):
        return True, 0.0   # is_nan=True, value=0.0 で保存
    return False, float(value)
```

**`_log_params()` (1516行) の重複チェック:**

```
1. 既存 params を取得
2. 同じ key で異なる value → MlflowException (INVALID_PARAMETER_VALUE)
3. 既存と同じ value → スキップ
4. 新規のみ session.add_all()
```

**`_set_tags()` (1621行) のリトライ:**

```
1. 現在のタグを取得
2. 既存タグ → value を上書き
3. 新規タグ → INSERT
4. IntegrityError 時: 指数バックオフ + jitter で最大 3 回リトライ
   sleep = (2^attempt - 1) + random.uniform(0, 1)
```

`MLFLOW_RUN_NAME` タグは `set_tag()` で別途処理（runs.name カラムも更新）。

### 3-5. `_search_runs()` 実装 (1726行)

**フィルター式の変換 (`_get_sqlalchemy_filter_clauses`):**

| フィルター種別                   | 変換先                                                          |
| -------------------------------- | --------------------------------------------------------------- |
| `attributes.status = "RUNNING"`  | `WHERE SqlRun.status = 'RUNNING'`                               |
| `attributes.run_name = "my_run"` | `INNER JOIN tags WHERE key='mlflow.runName' AND value='my_run'` |
| `metrics.accuracy > 0.9`         | `INNER JOIN latest_metrics WHERE key='accuracy' AND value>0.9`  |
| `params.lr <= 0.01`              | `INNER JOIN params WHERE key='lr' AND value<='0.01'`            |
| `tags.env = "prod"`              | `INNER JOIN tags WHERE key='env' AND value='prod'`              |
| `datasets.name = "ds"`           | `INNER JOIN datasets INNER JOIN inputs WHERE name='ds'`         |

**ORDER BY の NULL/NaN 処理:**

MySQL は `NULLS LAST` 構文非対応のため、`CASE WHEN` で代替:

```sql
-- metrics の場合
SELECT CASE WHEN is_nan=1 THEN 1 WHEN value IS NULL THEN 2 ELSE 0 END,
       value
FROM latest_metrics
ORDER BY case_expr ASC, value ASC
```

有効値（0）→ NULL（1）→ NaN（1）の順で並ぶ。

**ページネーション:**

```
1. offset = base64_decode(page_token)
2. LIMIT max_results + 1 で余分に取得
3. 結果が max_results + 1 個 → next_page_token = base64_encode(offset + max_results)
4. クライアントには max_results 個のみ返す
```

**Eager Loading (871行):**

```python
@staticmethod
def _get_eager_run_query_options():
    return [
        selectinload(SqlRun.latest_metrics),
        selectinload(SqlRun.params),
        selectinload(SqlRun.tags),
    ]
```

N+1 クエリ問題を `selectinload` で回避。`metrics`（全履歴）は `get_metric_history()` で別途取得。

### 3-6. ワークスペース対応

**`SqlAlchemyStore`（シングルテナント）:**

```python
@property
def supports_workspaces(self) -> bool:
    return False

def _filter_experiment_ids(self, session, experiment_ids):
    return experiment_ids  # フィルタなし

def _with_workspace_field(self, instance):
    instance.workspace = DEFAULT_WORKSPACE_NAME  # 常に "default"
```

**`WorkspaceAwareSqlAlchemyStore`（マルチテナント）:**

```python
def _get_query(self, session, model):
    query = super()._get_query(session, model)
    workspace = self._get_active_workspace()  # リクエストヘッダーから解決
    if model is SqlExperiment:
        return query.filter(SqlExperiment.workspace == workspace)
    if model is SqlRun:
        return query.join(SqlExperiment).filter(SqlExperiment.workspace == workspace)
    ...

def _filter_experiment_ids(self, session, experiment_ids):
    workspace = self._get_active_workspace()
    return [id for id, in session.query(SqlExperiment.experiment_id)
            .filter(SqlExperiment.experiment_id.in_(experiment_ids),
                    SqlExperiment.workspace == workspace).all()]
```

### 3-7. Alembic マイグレーション (`mlflow/store/db_migrations/`)

```
db_migrations/
├── alembic.ini
├── env.py
├── script.py.mako
└── versions/               ← 60+ ファイル
    ├── 89d4b8295536_create_latest_metrics_table.py
    ├── 90e64c465722_migrate_user_column_to_tags.py
    ├── 1b5f0d9ad7c1_add_workspace_columns_and_catalog.py
    └── ...
```

**初期スキーマ:** `dbmodels/initial_models.py`（v0.9.1 時点）

**ワークスペース対応マイグレーション (`1b5f0d9ad7c1`):**

```python
_WORKSPACE_TABLES = [
    "experiments", "registered_models", "model_versions",
    "registered_model_tags", "model_version_tags", ...
]
# 各テーブルに workspace VARCHAR(63) DEFAULT 'default' を追加
# Unique インデックスを (workspace, name) に変更
```

---

## 4. 設計の Why

### なぜ `latest_metrics` を別テーブルにするか

`metrics` は全履歴（ステップ数 × メトリクス数）で数百万行になりうる。
`search_runs()` で `ORDER BY metrics.accuracy` するたびに全履歴を集計すると O(n) コスト。
`latest_metrics` に最新値だけ保持することで、検索時のフィルター・ソートが O(1) で可能になる。

### なぜ `log_metrics` で IntegrityError をリトライするか

同じ `(key, timestamp, step, value, is_nan)` の組み合わせは PK として一意。
分散学習や再実行で同一メトリクスを送ると PK 衝突するが、これは冪等性のある「同じデータの重複送信」として許容される。
衝突した場合は差分だけ INSERT することで、重複送信を安全に処理する。

### なぜ `_set_tags` に指数バックオフがあるか

複数プロセスが同じ Run に同時にタグを書き込むと `IntegrityError` が発生する。
最大 3 回・指数バックオフ + ランダム jitter でリトライすることで、
デッドロックなしに並行タグ設定を安全に処理する。

### なぜ ORDER BY に CASE WHEN が必要か

MySQL は `ORDER BY value ASC NULLS LAST` 構文を持たない。
`CASE WHEN value IS NULL THEN 1 ELSE 0 END, value ASC` で NULL を末尾に追いやる。
NaN はメトリクスとして意味を持たないため、さらに後ろ（CASE 値 = 2）に配置する。

### なぜ selectinload で Eager Loading するか

`get_run()` や `search_runs()` で Run を取得すると、tags / params / latest_metrics に
アクセスするたびに追加クエリが走る（N+1 問題）。
`selectinload` により `WHERE run_uuid IN (...)` の一括クエリに変換され、
Run 数に比例したクエリ数を 3 本（tags / params / latest_metrics）に固定できる。

---

## 5. 障害・エラーハンドリング観点

### パラメータ上書き禁止

```python
# 同じキーで異なる値を log_param() すると即座にエラー
if param.value != existing_params[param.key]:
    raise MlflowException(
        f"Changing param values is not allowed.",
        INVALID_PARAMETER_VALUE,
    )
```

再現性のため、パラメータは一度記録したら変更不可の設計。

### バッチサイズ制限

`_validate_batch_log_limits()` で上限チェック:

- 1 バッチで送れるメトリクス・パラメータ・タグの合計数に上限あり
- 上限超過は `INVALID_PARAMETER_VALUE` エラー

### 削除済み実験・Run へのログ

`_check_run_is_active(run)` で `lifecycle_stage` を確認。
`DELETED` の Run への `log_batch()` は `MlflowException` で拒否。

### ワークスペース整合性

シングルテナント（`SqlAlchemyStore`）のコードを変更する際、
`WorkspaceAwareSqlAlchemyStore` が `_get_query()` 等をオーバーライドしているため、
ワークスペース分岐パスを削除するとマルチテナント環境が壊れる（CLAUDE.md 指示）。
関連テスト: `tests/store/tracking/test_sqlalchemy_store_workspace.py`

---

## 6. 関連ファイル

- `mlflow/store/tracking/sqlalchemy_store.py` — メイン実装（2000行超）
- `mlflow/store/tracking/sqlalchemy_workspace_store.py` — マルチテナント対応サブクラス
- `mlflow/store/tracking/dbmodels/models.py` — SQLAlchemy ORM モデル
- `mlflow/store/tracking/dbmodels/initial_models.py` — v0.9.1 初期スキーマ
- `mlflow/store/db_migrations/versions/` — Alembic マイグレーション（60+ ファイル）
- `mlflow/store/db_migrations/alembic.ini` — Alembic 設定
- `mlflow/store/tracking/abstract_store.py` — 抽象基底クラス
- `tests/store/tracking/test_sqlalchemy_store.py` — テスト
- `tests/store/tracking/test_sqlalchemy_store_workspace.py` — ワークスペーステスト
