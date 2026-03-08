# MLflow Server

## 1. 概念（1行サマリー + 設計思想）

MLflow Server は **Flask（既存 REST API）と FastAPI（新規 API）のハイブリッド構成** で、
Protobuf サービス定義からエンドポイントを自動生成し、Store 抽象化レイヤーへ委譲する。

---

## 2. 全体処理フロー

### 2-1. サーバー起動アーキテクチャ

```mermaid
graph TD
    CLI["mlflow server CLI<br/>_run_server()"] --> ENV["環境変数マップ構築<br/>BACKEND_STORE_URI<br/>ARTIFACT_ROOT 等"]
    ENV --> WS{"WSGIサーバー選択"}
    WS -->|デフォルト| UV["Uvicorn (ASGI)"]
    WS -->|オプション| GU["Gunicorn"]
    WS -->|Windows| WA["Waitress"]
    UV --> FA["FastAPI App<br/>fastapi_app.py"]
    GU --> FL["Flask App<br/>__init__.py"]
    WA --> FL
    FA --> MW["ミドルウェア積載<br/>Security / Workspace"]
    MW --> FR["FastAPI ネイティブルーター<br/>otel / job / gateway / assistant"]
    MW --> FM["Flask WSGI マウント<br/>キャッチオール"]
    FM --> FH["Flask ハンドラー群<br/>handlers.py"]
```

### 2-2. リクエスト処理パイプライン

```mermaid
sequenceDiagram
    participant C as クライアント
    participant UV as Uvicorn
    participant FA as FastAPI
    participant FL as Flask
    participant H as ハンドラー
    participant S as Store

    C->>UV: POST /api/2.0/mlflow/runs/log-metric
    UV->>FA: ASGI dispatch
    FA->>FA: Security Middleware (CORS/Host検証)
    FA->>FA: Workspace Middleware (ヘッダーから解決)
    FA->>FL: WSGIMiddleware (キャッチオール)
    FL->>FL: workspace_before_request_handler()
    FL->>H: _log_metric() (Flask ルートマッピング)
    H->>H: @catch_mlflow_exception
    H->>H: _get_request_message() → Protobuf パース
    H->>S: _get_tracking_store().log_metric()
    S-->>H: 完了
    H-->>C: JSON レスポンス 200 OK
```

---

## 3. 実装詳細

### 3-1. サーバー起動 (`mlflow/server/__init__.py`)

**グローバル Flask アプリ (66行):**

```python
app = Flask(__name__, static_folder=REL_STATIC_DIR)
```

**`_run_server()` (320行) の主な処理:**

1. 環境変数マップ構築 (352行) — `_MLFLOW_SERVER_FILE_STORE`、`_MLFLOW_SERVER_ARTIFACT_ROOT` 等
2. WSGI サーバー選択 (384行)
   - Uvicorn (デフォルト・推奨) → FastAPI → Flask WSGIMiddleware
   - Gunicorn / Waitress → Flask 直接
3. Flask ルート登録 (82行)

   ```python
   app.before_request(workspace_before_request_handler)
   for http_path, handler, methods in handlers.get_endpoints():
       app.add_url_rule(http_path, handler.__name__, handler, methods=methods)
   ```

4. カスタムルート (98〜180行) — `/health`、`/version`、`/get-artifact`、`/static-files/<path>`、`/`（React SPA）
5. 子プロセス実行 (468行) + シグナル転送 (475行)

### 3-2. FastAPI アプリ (`mlflow/server/fastapi_app.py`)

```
FastAPI App
├── Security Middleware (CORS / Host 検証)
├── Workspace Middleware (ヘッダー解決)
├── FastAPI ネイティブルーター
│   ├── otel_router      — OpenTelemetry
│   ├── job_api_router   — ジョブ投入・状態管理
│   ├── gateway_router   — LLM ゲートウェイ
│   └── assistant_router — AI アシスタント
└── Flask WSGI マウント (/) — 既存 API すべて
```

`create_fastapi_app()` (61行): Flask アプリを `WSGIMiddleware` でマウントするキャッチオール構成。

### 3-3. REST API ハンドラー (`mlflow/server/handlers.py`)

6451 行。Protobuf サービス定義からエンドポイントを自動生成する。

**エンドポイント登録 (`get_endpoints()`, 5428行):**

```python
def get_endpoints(get_handler=get_handler):
    return (
        get_service_endpoints(MlflowService, get_handler)            # Tracking API
        + get_service_endpoints(ModelRegistryService, get_handler)   # Model Registry
        + get_service_endpoints(MlflowArtifactsService, get_handler) # Artifacts
        + get_service_endpoints(WebhookService, get_handler)         # Webhooks
        + [("/graphql", _graphql, ["GET", "POST"])]
        + get_gateway_endpoints()
        + ...
    )
```

**Protobuf → Flask パス変換 (5392行):**

- `{run_id}` → `<run_id>`（Flask パスパラメーター形式）
- 各エンドポイントは `/api/2.0/mlflow/*` と `/ajax-api/2.0/mlflow/*` の両方に登録

**ハンドラー辞書 (`HANDLERS`, 6284行):** 100+ エントリー

| カテゴリ       | 例                                                      | 行     |
| -------------- | ------------------------------------------------------- | ------ |
| Tracking       | `_create_experiment`, `_create_run`, `_log_metric`      | 1284〜 |
| Model Registry | `_create_registered_model`, `_create_model_version`     | 2317〜 |
| Artifacts      | `_download_artifact`, `_upload_artifact`                | 3000〜 |
| Tracing        | `_start_trace_v3`, `_search_traces_v3`                  | 3500〜 |
| Gateway        | `_list_supported_providers`, `_invoke_scorer_handler`   | 4000〜 |
| Workspace      | `_list_workspaces_handler`, `_create_workspace_handler` | 1120〜 |

### 3-4. デコレーターチェーン

ハンドラー関数には複数のデコレーターが重なる:

```python
@catch_mlflow_exception          # 991行: MlflowException → JSON エラーレスポンス
@_disable_if_artifacts_only      # 1028行: artifacts-only モード時は 503
@_disable_unless_serve_artifacts # 1046行: serve_artifacts 未設定時は 503
@_disable_if_workspaces_disabled # 1060行: workspace 機能無効時は 503
def _some_handler():
    ...
```

`@catch_mlflow_exception` の実装 (991行):

```python
def catch_mlflow_exception(func):
    @wraps(func)
    def wrapper(*args, **kwargs):
        try:
            return func(*args, **kwargs)
        except MlflowException as e:
            response = Response(mimetype="application/json")
            response.set_data(e.serialize_as_json())
            response.status_code = e.get_http_status_code()
            return response
    return wrapper
```

### 3-5. リクエストパース (`_get_request_message`, 885行)

```
GET リクエスト → クエリパラメーターから JSON 構築
POST リクエスト → リクエストボディを JSON パース
     ↓
Protobuf デシリアライズ (parse_dict)
     ↓
スキーマ検証 (_validate_request_json_with_schema)
     ↓
Protobuf メッセージオブジェクトを返す
```

### 3-6. Store レジストリ (`handlers.py:342`)

```python
class TrackingStoreRegistryWrapper(TrackingStoreRegistry):
    def __init__(self):
        self.register("file", self._get_file_store)
        for scheme in DATABASE_ENGINES:          # sqlite / postgresql / mysql 等
            self.register(scheme, self._get_sqlalchemy_store)
        self.register("databricks", self._get_databricks_rest_store)
        self.register_entrypoints()              # サードパーティ拡張
```

Store はグローバルキャッシュ (`_tracking_store`) で再利用。

**URI スキーム → Store 実装:**

| URI プレフィックス                     | Store クラス                                        |
| -------------------------------------- | --------------------------------------------------- |
| `file://`                              | `FileStore`                                         |
| `sqlite://` `postgresql://` `mysql://` | `SQLAlchemyStore` / `WorkspaceAwareSQLAlchemyStore` |
| `databricks://`                        | `DatabricksTracingRestStore`                        |

### 3-7. ワークスペース対応 (`mlflow/server/workspace_helpers.py`)

リクエストヘッダー `X-MLflow-Workspace` からワークスペースを解決し、
スレッドローカル `workspace_context` に保存。Store がこれを参照してデータを分離する。

```
before_request → resolve_workspace_from_header(header_value)
              → workspace_context.set_server_request_workspace(name)
teardown_request → workspace_context.clear_server_request_workspace()
```

`/mlflow/server-info` エンドポイントはワークスペース解決をスキップ (99行)。

### 3-8. 認証・認可 (`mlflow/server/auth/`)

| ファイル              | 役割                                                     |
| --------------------- | -------------------------------------------------------- |
| `routes.py`           | 認証 REST エンドポイント定義 (`/api/2.0/mlflow/users/*`) |
| `sqlalchemy_store.py` | ユーザー・パーミッション DB（SQLAlchemy + Alembic）      |
| `permissions.py`      | 実験・モデルへのパーミッション管理                       |
| `config.py`           | 認証設定                                                 |
| `db/migrations/`      | Alembic マイグレーション                                 |

**認証エンドポイント例:**

- `POST /api/2.0/mlflow/users/create` — ユーザー作成
- `POST /api/2.0/mlflow/experiments/permissions/create` — 実験パーミッション付与
- `GET /api/2.0/mlflow/experiments/permissions/get` — パーミッション確認

### 3-9. セキュリティ (`mlflow/server/security.py`)

`init_security_middleware(app)` で以下を設定:

1. **Host ヘッダー検証** — DNS Rebinding 攻撃対策
2. **CORS** — `flask-cors` で許可オリジン制御
3. **セキュリティヘッダー** — X-Frame-Options 等

### 3-10. ゲートウェイ API (`mlflow/server/gateway_api.py`)

FastAPI ネイティブルーター。LLM プロバイダー（OpenAI / Claude / Gemini 等）への統一インターフェース。

```
POST /gateway/{endpoint_name}/mlflow/invocations
  → プロバイダー呼び出し
  → Tracing 統合
  → 予算チェック（gateway_budget.py）
  → ストリーミングレスポンス対応
```

### 3-11. ジョブ API (`mlflow/server/job_api.py`)

FastAPI ルーター。バックエンドは Huey SQLite キュー (`jobs/`)。

| エンドポイント                             | 役割             |
| ------------------------------------------ | ---------------- |
| `POST /ajax-api/3.0/jobs/`                 | ジョブ投入       |
| `GET /ajax-api/3.0/jobs/{job_id}`          | ジョブ状態取得   |
| `PATCH /ajax-api/3.0/jobs/cancel/{job_id}` | ジョブキャンセル |
| `POST /ajax-api/3.0/jobs/search`           | ジョブ検索       |

---

## 4. 設計の Why

### なぜ Flask + FastAPI のハイブリッドか

既存の 100+ REST API は Protobuf ドリブンで Flask に密結合している。
新機能（Gateway、Jobs、OpenTelemetry、Assistant）は非同期処理や WebSocket が必要なため
FastAPI ネイティブで実装し、Flask を `WSGIMiddleware` でマウントすることで後方互換を維持している。

### なぜ Protobuf ドリブン API か

- `.proto` ファイルが API の Single Source of Truth になる
- `get_service_endpoints()` が Protobuf メタデータを読み、Flask ルートを自動生成
- クライアント SDK（Python/Java/Go 等）も同じ Protobuf 定義から生成できる
- 型安全なシリアライズ/デシリアライズ

### なぜ Store をグローバルキャッシュするか

`_tracking_store` はサーバープロセス起動時に一度だけ解決し、
リクエストごとに URI 解析・DB 接続確立をしないため。
ワーカープロセス単位でキャッシュされる（マルチプロセスでは共有しない）。

### なぜワークスペースをリクエストヘッダーで渡すか

1 つの MLflow サーバーで複数テナント（ワークスペース）を扱う場合、
URL パスに埋め込むと全エンドポイントの変更が必要になる。
ヘッダー方式なら既存クライアントへの影響を最小化できる。

---

## 5. 障害・エラーハンドリング観点

### エラー応答の流れ

```
Handler で MlflowException 発生
  → @catch_mlflow_exception がキャッチ
  → e.get_http_status_code() でHTTPステータス決定
  → e.serialize_as_json() でJSON化
  → レスポンス返却（500以上はDEBUGログ出力）
```

### artifacts-only モード

`_MLFLOW_SERVER_ARTIFACTS_ONLY` が設定されている場合、
Tracking / Model Registry エンドポイントはすべて 503 を返す。
アーティファクトプロキシ専用サーバーとして動作させるユースケース向け。

### ワークスペース解決失敗

- ヘッダーが不正 → `MlflowException` → `workspace_before_request_handler` が早期 return（エラー Response）
- ワークスペース機能無効でヘッダーを送ると → `FEATURE_DISABLED` エラー

### Store 接続失敗

Store 初期化失敗は `_get_tracking_store()` で発生し、`@catch_mlflow_exception` が 500 で返す。
SQLAlchemy Store の接続プール切れは `OperationalError` が `MlflowException` に変換される。

### セキュリティ関連

- Host ヘッダー不正 → 403（セキュリティミドルウェア）
- CORS 違反 → 403（`flask-cors` によるプリフライト拒否）

---

## 6. 主要な環境変数

| 変数名                           | 説明                                         |
| -------------------------------- | -------------------------------------------- |
| `_MLFLOW_SERVER_FILE_STORE`      | バックエンド Store URI                       |
| `_MLFLOW_SERVER_REGISTRY_STORE`  | Model Registry URI                           |
| `_MLFLOW_SERVER_ARTIFACT_ROOT`   | デフォルト artifact ルート                   |
| `_MLFLOW_SERVER_SERVE_ARTIFACTS` | Artifact プロキシ有効化                      |
| `_MLFLOW_SERVER_ARTIFACTS_ONLY`  | Artifacts-only モード                        |
| `_MLFLOW_STATIC_PREFIX`          | 静的ファイルプレフィックス                   |
| `_MLFLOW_SGI_NAME`               | WSGI サーバー名（uvicorn/gunicorn/waitress） |
| `MLFLOW_FLASK_SERVER_SECRET_KEY` | Flask セッションキー                         |
| `_MLFLOW_HUEY_STORAGE_PATH`      | Huey SQLite パス（ジョブキュー）             |
| `prometheus_multiproc_dir`       | Prometheus メトリクスディレクトリ            |

---

## 関連ファイル

- `mlflow/server/__init__.py` — Flask アプリ初期化・`_run_server()`
- `mlflow/server/fastapi_app.py` — FastAPI ラッパー・WSGI マウント
- `mlflow/server/handlers.py` — REST API ハンドラー全体（6451行）
- `mlflow/server/workspace_helpers.py` — ワークスペース解決
- `mlflow/server/security.py` — セキュリティミドルウェア
- `mlflow/server/auth/` — 認証・認可
- `mlflow/server/gateway_api.py` — LLM ゲートウェイ API
- `mlflow/server/job_api.py` — ジョブ API
- `mlflow/server/constants.py` — 内部定数
