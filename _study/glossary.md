# 用語集（MLflow / MLOps）

## MLflow コアエンティティ

### Experiment（実験）

ML の実験単位。複数の Run をグループ化するコンテナ。
`mlflow/entities/experiment.py`

| フィールド          | 型             | 説明                       |
| ------------------- | -------------- | -------------------------- |
| `experiment_id`     | str            | 一意 ID（整数を文字列化）  |
| `name`              | str            | 実験名（一意）             |
| `artifact_location` | str            | アーティファクト保存先 URI |
| `lifecycle_stage`   | str            | `active` / `deleted`       |
| `tags`              | Dict[str, str] | 実験レベルのタグ           |

### Run（実行）

1回のモデル学習・評価の記録単位。Experiment 配下に属する。
`mlflow/entities/run.py`

| フィールド      | 型        | 説明                                         |
| --------------- | --------- | -------------------------------------------- |
| `run_id`        | str       | UUID形式の一意 ID                            |
| `experiment_id` | str       | 所属 Experiment の ID                        |
| `status`        | RunStatus | `RUNNING` / `FINISHED` / `FAILED` / `KILLED` |
| `start_time`    | int       | Unix timestamp (ms)                          |
| `end_time`      | int       | Unix timestamp (ms)                          |
| `artifact_uri`  | str       | この Run のアーティファクト URI              |

### Metric（メトリクス）

数値の時系列記録（損失・精度等）。ステップ・タイムスタンプ付き。
`mlflow/entities/metric.py`

```python
Metric(key="loss", value=0.42, timestamp=1700000000000, step=10)
```

### Param（パラメータ）

実験のハイパーパラメータ。文字列 key-value。Run あたり 1 回のみ記録可能。
`mlflow/entities/param.py`

### Tag（タグ）

任意のメタデータ。Run・Experiment 両方に付与可能。後から更新可能。
`mlflow/entities/run_tag.py`

### Artifact（アーティファクト）

Run に関連するファイル（モデル、プロット、データセット等）。
ArtifactStore（S3/GCS/Local）に保存される。
`mlflow/store/artifact/artifact_repo.py`

---

## モデル管理エンティティ

### RegisteredModel（登録済みモデル）

名前付きのモデル。複数の ModelVersion を持つ。
`mlflow/entities/model_registry/registered_model.py`

### ModelVersion（モデルバージョン）

RegisteredModel の 1 バージョン。`source` で元の Run の artifact を参照する。

| ステージ     | 意味                     |
| ------------ | ------------------------ |
| `None`       | 未割り当て（デフォルト） |
| `Staging`    | テスト中                 |
| `Production` | 本番稼働中               |
| `Archived`   | 廃止済み                 |

---

## LLM / トレーシングエンティティ

### Trace（トレース）

1回の LLM アプリ呼び出し全体の記録。複数の Span を含む木構造。
`mlflow/entities/trace.py`

### Span（スパン）

Trace 内の個別操作（LLM 呼び出し、ツール実行等）。OpenTelemetry の Span に対応。
`mlflow/entities/span.py`

| フィールド           | 説明                                   |
| -------------------- | -------------------------------------- |
| `span_id`            | 16 進数 ID                             |
| `trace_id`           | 所属 Trace の ID                       |
| `parent_id`          | 親 Span の ID（ルートは None）         |
| `span_type`          | `LLM`, `CHAIN`, `TOOL`, `RETRIEVER` 等 |
| `inputs` / `outputs` | スパンの入出力                         |
| `attributes`         | 任意メタデータ                         |

### LoggedModel（ログ済みモデル）

`mlflow.log_model()` で記録されたモデル。Run と Model Registry の橋渡し。
`mlflow/entities/logged_model.py`

---

## ストアコンポーネント

### Backend Store（バックエンドストア）

実験・Run・メトリクス等のメタデータを保存するストレージ。

| 実装            | URI 形式                 | 用途                 |
| --------------- | ------------------------ | -------------------- |
| FileStore       | `mlruns/` (デフォルト)   | ローカル開発         |
| SQLAlchemyStore | `sqlite:///mlflow.db` 等 | チーム共有・本番     |
| RestStore       | `http://server:5000`     | リモートサーバー経由 |

### Artifact Store（アーティファクトストア）

モデルファイル・プロット等のバイナリを保存するストレージ。

| 実装                  | URI 形式              |
| --------------------- | --------------------- |
| LocalArtifactRepo     | `file:///path/to/dir` |
| S3ArtifactRepo        | `s3://bucket/path`    |
| GCSArtifactRepo       | `gs://bucket/path`    |
| AzureBlobArtifactRepo | `wasbs://...`         |

---

## API レイヤー

### Fluent API

`mlflow.*` 関数群。「現在アクティブな Run」を暗黙的に管理する高レベル API。
`mlflow/tracking/fluent.py`

```python
with mlflow.start_run():
    mlflow.log_param("lr", 0.01)
    mlflow.log_metric("loss", 0.42)
```

### MlflowClient

任意の Run/Experiment を操作できる低レベル API。
`mlflow/tracking/client.py`

---

## MLOps 用語

| 用語                    | 説明                                                          |
| ----------------------- | ------------------------------------------------------------- |
| **MLOps**               | ML システムの開発・運用の自動化・標準化                       |
| **Champion-Challenger** | 本番モデル(Champion)と挑戦モデル(Challenger)の比較評価        |
| **Shadow Deployment**   | 本番と並行して新モデルを実行し比較（結果は使わない）          |
| **Reproducibility**     | 同じコード・データ・環境で同じ結果が得られること              |
| **Lineage**             | データ→学習→モデル→予測の系譜追跡                             |
| **Data Drift**          | 本番データの分布が学習時と乖離する現象                        |
| **AutoML**              | ハイパーパラメータ探索・モデル選択の自動化                    |
| **pyfunc**              | MLflow の統一モデルインターフェース（`predict(data)` を持つ） |

---

## 略称一覧

| 略称   | 正式名称                                  |
| ------ | ----------------------------------------- |
| OTel   | OpenTelemetry                             |
| OTEL   | OpenTelemetry                             |
| MLflow | Machine Learning Flow                     |
| LLM    | Large Language Model                      |
| RAG    | Retrieval-Augmented Generation            |
| pyfunc | Python Function (MLflow モデルフレーバー) |
| UC     | Unity Catalog (Databricks)                |
