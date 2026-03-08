# MLflow アーキテクチャ全体像

## 1. 概念（1行サマリー）

MLflow は **実験追跡・モデル管理・推論サービング** を統合した MLOps プラットフォームで、
ローカルファイルから分散 DB まで同一 API で扱えるストア抽象化が設計の核心。

---

## 2. 機能ブロック概要

| 機能               | 役割                                                          | 主要ソース                     |
| ------------------ | ------------------------------------------------------------- | ------------------------------ |
| **Tracking**       | 実験（Experiment）・実行（Run）・メトリクス・パラメータの記録 | `mlflow/tracking/`             |
| **Model Registry** | モデルバージョニング・ステージ管理（Staging/Production）      | `mlflow/store/model_registry/` |
| **Projects**       | 再現可能な ML プロジェクト実行（MLproject ファイル）          | `mlflow/projects/`             |
| **Model Serving**  | pyfunc ラッパーによる統一モデルサービング                     | `mlflow/pyfunc/`               |
| **Tracing**        | OpenTelemetry ベースの LLM・AI アプリトレーシング             | `mlflow/tracing/`              |
| **Evaluation**     | LLM 評価メトリクス（GenAI Judge 等）                          | `mlflow/metrics/genai/`        |

---

## 3. 全体アーキテクチャ図

```mermaid
graph TB
    subgraph "クライアント層"
        FA[Fluent API<br/>mlflow.log_metric() etc]
        CA[MlflowClient<br/>tracking/client.py]
    end

    subgraph "サーバー層"
        FS[Flask App<br/>server/__init__.py]
        FFA[FastAPI Wrapper<br/>server/fastapi_app.py]
        FFA --> FS
    end

    subgraph "Store 抽象化"
        TS[AbstractStore<br/>store/tracking/abstract_store.py]
        MRS[AbstractModelRegistryStore]
        AS[ArtifactRepository<br/>store/artifact/artifact_repo.py]
    end

    subgraph "Backend Store 実装"
        SQL[SQLAlchemyStore<br/>SQLite / PostgreSQL / MySQL]
        FILE[FileStore<br/>ローカルファイルシステム]
        REST[RestStore<br/>リモートサーバー経由]
    end

    subgraph "Artifact Store 実装"
        LOCAL[LocalArtifactRepo]
        S3[S3ArtifactRepo]
        BLOB[AzureBlobArtifactRepo]
        GCS[GCSArtifactRepo]
    end

    FA --> CA
    CA -->|ローカル実行| TS
    CA -->|リモートサーバー| REST
    REST --> FFA
    FS --> TS
    TS --> SQL
    TS --> FILE
    MRS --> SQL
    AS --> LOCAL
    AS --> S3
    AS --> BLOB
    AS --> GCS
```

---

## 4. コンポーネント間のデータフロー

### 実験記録の基本フロー

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant FL as Fluent API<br/>(mlflow.tracking.fluent)
    participant C as MlflowClient
    participant S as Store<br/>(SQLAlchemy/File/Rest)
    participant DB as Backend DB<br/>(SQLite/PostgreSQL)
    participant AR as Artifact Store<br/>(S3/GCS/Local)

    U->>FL: mlflow.start_run()
    FL->>C: create_run(experiment_id)
    C->>S: create_run()
    S->>DB: INSERT INTO runs ...

    U->>FL: mlflow.log_metric("loss", 0.1)
    FL->>C: log_metric(run_id, ...)
    C->>S: log_metric()
    S->>DB: INSERT INTO metrics ...

    U->>FL: mlflow.log_artifact("model.pkl")
    FL->>C: log_artifact(run_id, ...)
    C->>AR: log_artifact()
    AR->>S3: upload file
```

---

## 5. サーバー構成（Flask + FastAPI）

`mlflow/server/fastapi_app.py` は FastAPI アプリが Flask アプリを **WSGIMiddleware** でラップする構成。
既存 REST API 互換を保ちながら新機能（GenAI、ワークスペース等）を FastAPI ルーターで追加。

```
FastAPI App (fastapi_app.py)
├── /api/2.0/*        → Flask App (WSGIMiddleware) — 既存 REST API
├── /ajax-api/*       → Flask App (WSGIMiddleware)
├── /api/gateway/*    → gateway_router (FastAPI)
├── /api/tracing/*    → otel_router (FastAPI)
└── /api/job/*        → job_api_router (FastAPI)
```

---

## 6. Store 抽象化レイヤー

MLflow の最重要設計パターン。ストレージバックエンドを差し替え可能にする。

| Store 種別     | 抽象クラス                   | 主要実装                                                 |
| -------------- | ---------------------------- | -------------------------------------------------------- |
| Tracking Store | `AbstractStore`              | `SQLAlchemyStore`, `FileStore`, `RestStore`              |
| Model Registry | `AbstractModelRegistryStore` | `SqlAlchemyStore` (model_registry), `UnityCatalogStore`  |
| Artifact       | `ArtifactRepository`         | `LocalArtifactRepo`, `S3ArtifactRepo`, `GCSArtifactRepo` |

ストアは `MLFLOW_TRACKING_URI` で選択される：

- `mlruns/` → FileStore
- `sqlite:///mlflow.db` → SQLAlchemyStore
- `http://server:5000` → RestStore

---

## 7. Fluent API vs MlflowClient

| 観点         | Fluent API (`mlflow.*`)     | MlflowClient                         |
| ------------ | --------------------------- | ------------------------------------ |
| 対象         | 「現在のアクティブな Run」  | 任意の Run/Experiment                |
| スレッド管理 | スレッドローカルで自動管理  | 呼び出し元が管理                     |
| 主なユーザー | ML エンジニア（学習コード） | MLOps エンジニア（自動化スクリプト） |
| ソース       | `mlflow/tracking/fluent.py` | `mlflow/tracking/client.py`          |

---

## 8. Tracing（LLM トレーシング）

`mlflow/tracing/` は OpenTelemetry をベースに LLM 呼び出しのスパン（Span）を追跡する。
`@mlflow.trace` デコレータや `mlflow.tracing.enable()` で自動計装が有効になる。

主要コンポーネント：

- `provider.py` — TracerProvider の初期化・スパン生成
- `processor/` — スパンをバッファリングして Trace としてエクスポート
- `export/` — MLflow Tracking Server へのエクスポート
- `enablement.py` — 各 LLM フレームワーク（OpenAI, LangChain 等）への自動計装

---

## 9. 各コンポーネントドキュメント（優先度順）

| 優先度 | ドキュメント                               | 内容                                                |
| ------ | ------------------------------------------ | --------------------------------------------------- |
| ★★★    | [tracking.md](tracking.md)                 | 実験追跡のコアロジック（Fluent API → Store）        |
| ★★★    | [server.md](server.md)                     | Flask REST API + FastAPI ラッパー構成               |
| ★★★    | [tracing.md](tracing.md)                   | OpenTelemetry ベースの LLM トレーシング             |
| ★★     | [model-registry.md](model-registry.md)     | モデルバージョニング・ステージ管理                  |
| ★★     | [artifacts.md](artifacts.md)               | アーティファクト管理・ストレージ抽象化              |
| ★★     | [plugin-system.md](plugin-system.md)       | 統合プラグインパターン（LangChain, OpenAI 等）      |
| ★      | [genai-evaluation.md](genai-evaluation.md) | LLM 評価メトリクス                                  |
| ★      | [python-patterns.md](python-patterns.md)   | 横断的な Python パターン（Pydantic, SQLAlchemy 等） |

---

## 10. コードリーディングの起点

| 起点             | ファイル                                    | 理由                           |
| ---------------- | ------------------------------------------- | ------------------------------ |
| Fluent API       | `mlflow/tracking/fluent.py`                 | `mlflow.log_metric()` 等の実装 |
| Client           | `mlflow/tracking/client.py`                 | 全操作の中心（3000行超）       |
| SQLAlchemy Store | `mlflow/store/tracking/sqlalchemy_store.py` | DB 永続化の実装                |
| File Store       | `mlflow/store/tracking/file_store.py`       | ローカルファイル実装           |
| Server エントリ  | `mlflow/server/__init__.py`                 | Flask app の定義               |
| FastAPI ラッパー | `mlflow/server/fastapi_app.py`              | FastAPI + WSGI の統合          |
| Tracing Provider | `mlflow/tracing/provider.py`                | OTel TracerProvider            |
| エンティティ     | `mlflow/entities/`                          | Run/Experiment/Span 等の型定義 |
