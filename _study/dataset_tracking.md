# MLflow Dataset Tracking — NestJS 開発者向けガイド

## TL;DR

MLflow Dataset Tracking は「どのデータで学習・評価したかを Run に紐付けて再現性を管理する機能」。
NestJS でいえば **`package-lock.json` の依存バージョン固定** に相当する。
8 文字の MD5 ハッシュでデータセットを識別し、後から同じデータで再現できる。

```python
dataset = mlflow.data.from_pandas(df, source="s3://bucket/train.csv")
with mlflow.start_run():
    mlflow.log_input(dataset, context="training")
# → Run に { name, digest="f0f3e026", source_type="s3" } が記録される
```

---

## NestJS との対応表

| Node.js / npm の概念 | MLflow Dataset Tracking の対応 |
|---------------------|--------------------------------|
| `package-lock.json` | `dataset.digest`（8文字 MD5 ハッシュ） |
| `npm install --save-exact` | `mlflow.log_input(dataset)` |
| `devDependencies` | `context="training"` / `"eval"` |
| `package.json` の `version` | `dataset.name` + `digest` |
| `npm audit` | データハッシュで意図しない変更を検知 |

---

## ディレクトリ構造

```
mlflow/data/
├── __init__.py              # 公開 API (from_pandas, from_numpy, log_input 等)
├── dataset.py               # Dataset 基底クラス（抽象）
├── dataset_source.py        # DatasetSource 基底クラス（抽象）
├── pandas_dataset.py        # Pandas DataFrame 用
├── numpy_dataset.py         # NumPy 配列用
├── spark_dataset.py         # PySpark DataFrame 用
├── polars_dataset.py        # Polars DataFrame 用
├── huggingface_dataset.py   # HuggingFace Dataset 用
├── tensorflow_dataset.py    # TensorFlow Dataset 用
├── meta_dataset.py          # メタデータのみ（大規模外部データ用）
├── digest_utils.py          # ハッシュ計算ユーティリティ
├── dataset_source_registry.py # DatasetSource の自動解決
├── code_dataset_source.py   # コード実行位置ソース
├── http_dataset_source.py   # HTTP/HTTPS URL ソース
├── delta_dataset_source.py  # Delta Lake テーブルソース
└── artifact_dataset_sources.py # S3, GCS, Azure 動的生成
```

---

## API リファレンス

### mlflow.log_input

```python
mlflow.log_input(
    dataset: Dataset,
    context: str | None = None,  # "training", "eval", "test", "validation"
    tags: dict[str, str] | None = None,
) -> None
```

### mlflow.log_inputs（複数同時）

```python
mlflow.log_inputs(
    datasets: list[Dataset],
    contexts: list[str | None],     # datasets と同じ長さ
    tags_list: list[dict | None],   # datasets と同じ長さ
) -> None
```

---

## ファクトリ関数一覧

### from_pandas

```python
dataset = mlflow.data.from_pandas(
    df=df,
    source="/path/to/data.csv",   # or "s3://...", DatasetSource, None
    targets="label",               # ターゲット列名
    name="my_dataset",             # 省略時は "dataset"
    digest=None,                   # 省略時は自動計算
    predictions="pred_col",        # 予測値列名（評価用）
)
```

### from_numpy

```python
features = np.random.rand(1000, 10)
targets = np.random.randint(0, 2, 1000)

dataset = mlflow.data.from_numpy(
    features=features,
    targets=targets,
    source="s3://bucket/arrays.npz",
    name="numpy_dataset",
)
```

### from_spark / load_delta

```python
# Spark DataFrame
spark_df = spark.read.parquet("s3://bucket/data/")
dataset = mlflow.data.from_spark(
    df=spark_df,
    path="s3://bucket/data/",
    targets="label",
)

# Delta テーブル（バージョン指定で再現性確保）
dataset = mlflow.data.load_delta(
    table_name="my_catalog.my_schema.my_table",
    version=5,           # ← このバージョンのデータを使ったと記録
    targets="label",
)
```

### from_polars

```python
import polars as pl

df = pl.read_csv("data.csv")
dataset = mlflow.data.from_polars(
    df=df,
    source="s3://bucket/data.csv",
    targets="target",
)
```

### from_huggingface

```python
from datasets import load_dataset

hf_ds = load_dataset("databricks/databricks-dolly-15k")
dataset = mlflow.data.from_huggingface(
    hf_ds,
    path="databricks/databricks-dolly-15k",
    targets="output",
)
```

---

## ハッシュ（digest）の計算仕組み

データセットの変更を検知するための指紋。`package-lock.json` の整合性チェックに相当。

### Pandas の場合

```python
# mlflow/data/digest_utils.py
MAX_ROWS = 10000   # 最初の 10,000 行のみハッシュ化（大規模データ対応）

def compute_pandas_digest(df) -> str:
    # 1. 最初の 10,000 行に制限
    # 2. 文字列・数値列のみを保持
    # 3. pd.util.hash_pandas_object() で各行をハッシュ化
    # 4. データフレーム長とカラム名も含める
    # 5. MD5 ハッシュを計算し、最初の 8 文字を返す
    return "f0f3e026"  # 例

def get_normalized_md5_digest(elements: list) -> str:
    md5 = hashlib.md5(usedforsecurity=False)
    for element in elements:
        md5.update(element)
    return md5.hexdigest()[:8]   # 8 文字
```

### Spark の場合（最適化）

大規模データを全件スキャンしないよう「セマンティックハッシュ」を使用する。
クエリ実行計画（論理構造）をハッシュ化するため、実データを読まずに高速。

```python
# 実データではなくクエリ実行計画のハッシュ
semantic_hash = self._df.semanticHash()
return get_normalized_md5_digest([np.int64(semantic_hash)])
```

### 各形式のプロファイル情報

| 形式 | プロファイル内容 |
|------|---------------|
| Pandas | `num_rows`, `num_elements` |
| NumPy | `features_shape`, `features_size`, `features_nbytes` |
| Spark | `approx_count`（近似行数） |
| Polars | `num_rows`, `num_elements` |

---

## DatasetSource の種類と自動解決

`source` 引数に文字列を渡すと、自動的に適切な `DatasetSource` が選ばれる。

```python
# source 文字列からの自動解決順序
# 1. s3:// → S3ArtifactDatasetSource
# 2. gs:// → GCSArtifactDatasetSource
# 3. wasbs:// → AzureDatasetSource
# 4. http(s):// → HTTPDatasetSource
# 5. /local/path → LocalArtifactDatasetSource
# 6. None → CodeDatasetSource（コード実行位置を記録）

dataset = mlflow.data.from_pandas(df, source="s3://my-bucket/data.parquet")
# → source_type = "s3"
```

| DatasetSource | タイプ | 対応 URI |
|--------------|--------|---------|
| `LocalArtifactDatasetSource` | `"local"` | `/path/to/file` |
| `S3ArtifactDatasetSource` | `"s3"` | `s3://bucket/...` |
| `GCSArtifactDatasetSource` | `"gs"` | `gs://bucket/...` |
| `AzureDatasetSource` | `"wasbs"` | `wasbs://...` |
| `HTTPDatasetSource` | `"http"` | `https://...` |
| `DeltaDatasetSource` | `"delta_table"` | テーブル名・バージョン |
| `SparkDatasetSource` | `"spark"` | テーブル名・SQL |
| `HuggingFaceDatasetSource` | `"huggingface"` | Hub のパス |
| `CodeDatasetSource` | `"code"` | コード実行位置（自動） |

---

## 実践パターン

### パターン 1: 学習・検証・テストデータを分けて記録

```python
import mlflow
import pandas as pd
from sklearn.model_selection import train_test_split

df = pd.read_csv("s3://my-bucket/all_data.csv")
train_df, temp_df = train_test_split(df, test_size=0.3)
val_df, test_df = train_test_split(temp_df, test_size=0.5)

train_ds = mlflow.data.from_pandas(train_df, source="s3://my-bucket/all_data.csv", targets="label")
val_ds   = mlflow.data.from_pandas(val_df,   source="s3://my-bucket/all_data.csv", targets="label")
test_ds  = mlflow.data.from_pandas(test_df,  source="s3://my-bucket/all_data.csv", targets="label")

with mlflow.start_run():
    mlflow.log_inputs(
        [train_ds, val_ds, test_ds],
        contexts=["training", "validation", "test"],
        tags_list=[
            {"split": "0.7", "random_seed": "42"},
            {"split": "0.15"},
            {"split": "0.15"},
        ]
    )
    # モデル学習...
```

### パターン 2: データバージョンをタグで管理

```python
with mlflow.start_run():
    dataset = mlflow.data.from_pandas(
        df=train_df,
        source="s3://bucket/train.parquet",
        name="customer_features_v2",
    )
    mlflow.log_input(
        dataset,
        context="training",
        tags={
            "data_version": "2024-01-15",
            "feature_engineering": "v3",
            "preprocessing": "standardized",
        }
    )
```

### パターン 3: Delta テーブルのバージョンで再現性確保

```python
# 特定バージョンのデータを記録（後で同じバージョンで再現できる）
with mlflow.start_run() as run:
    dataset = mlflow.data.load_delta(
        table_name="catalog.schema.training_data",
        version=42,           # このバージョンのデータを使用
        targets="label",
        name="training_v42",
    )
    mlflow.log_input(dataset, context="training")

# 後から再現する場合
run = mlflow.get_run(run.info.run_id)
dataset_inputs = run.inputs.dataset_inputs
source_info = json.loads(dataset_inputs[0].dataset.source)
# source_info = {"delta_table_name": "catalog.schema.training_data", "delta_table_version": 42}
# → 同じバージョンで再現可能
```

### パターン 4: 評価データセットと genai.evaluate() の連携

```python
import mlflow
import pandas as pd

eval_df = pd.read_csv("eval_dataset.csv")
eval_dataset = mlflow.data.from_pandas(
    eval_df,
    source="s3://bucket/eval_dataset.csv",
    name="rag_eval_v1",
)

with mlflow.start_run():
    # 評価データセットを記録
    mlflow.log_input(eval_dataset, context="eval")

    # LLM 評価実行
    result = mlflow.genai.evaluate(
        data=eval_df,
        scorers=[mlflow.genai.scorers.Correctness()],
    )
```

---

## 記録されたデータセット情報の取得

```python
from mlflow.tracking import MlflowClient
import json

client = MlflowClient()
run = client.get_run(run_id)

# データセット入力一覧
for dataset_input in run.inputs.dataset_inputs:
    ds = dataset_input.dataset

    print(f"Name:        {ds.name}")
    print(f"Digest:      {ds.digest}")         # 8 文字の MD5 ハッシュ
    print(f"Source Type: {ds.source_type}")    # "s3", "local", "delta_table", etc.
    print(f"Source:      {json.loads(ds.source)}")   # URI などの詳細
    print(f"Schema:      {json.loads(ds.schema)}")   # カラム定義
    print(f"Profile:     {json.loads(ds.profile)}")  # 行数・要素数

    # コンテキストタグ
    for tag in dataset_input.tags:
        if tag.key == "mlflow.data.context":
            print(f"Context:     {tag.value}")  # "training", "eval", etc.
        else:
            print(f"Tag:         {tag.key} = {tag.value}")
```

### Schema の構造

```python
# json.loads(dataset.schema) の例
{
    "mlflow_colspec": [
        {"name": "feature1", "type": "double", "required": True},
        {"name": "feature2", "type": "long",   "required": True},
        {"name": "label",    "type": "string",  "required": True},
    ]
}
```

### Profile の構造

```python
# Pandas の場合
{"num_rows": 1000, "num_elements": 3000}

# NumPy の場合
{"features_shape": [1000, 10], "features_size": 10000, "features_nbytes": 80000}
```

---

## 大規模外部データセットの追跡（MetaDataset）

実データをダウンロードせずにメタデータのみを記録する場合。

```python
from mlflow.data.meta_dataset import MetaDataset
from mlflow.data.http_dataset_source import HTTPDatasetSource

# 外部データセット（ダウンロードしない）
source = HTTPDatasetSource(
    url="https://ai.stanford.edu/~amaas/data/sentiment/aclImdb_v1.tar.gz"
)
dataset = MetaDataset(source=source, name="aclImdb_sentiment")

with mlflow.start_run():
    mlflow.log_input(dataset, context="training")
```

---

## NestJS アプリへの組み込みパターン

Python の ML パイプラインが記録したデータセット情報を NestJS から参照する。

```typescript
// mlflow-dataset.service.ts
@Injectable()
export class MlflowDatasetService {
  private readonly baseUrl = process.env.MLFLOW_TRACKING_URI;

  async getRunDatasets(runId: string): Promise<DatasetInfo[]> {
    const response = await fetch(
      `${this.baseUrl}/api/2.0/mlflow/runs/get?run_id=${runId}`
    );
    const run = await response.json();

    return run.run.inputs.dataset_inputs.map((input: any) => ({
      name: input.dataset.name,
      digest: input.dataset.digest,          // 再現性確認用のハッシュ
      sourceType: input.dataset.source_type,
      source: JSON.parse(input.dataset.source),
      schema: JSON.parse(input.dataset.schema ?? '{}'),
      context: input.tags.find((t: any) => t.key === 'mlflow.data.context')?.value,
    }));
  }
}
```

---

## まとめ

| ユースケース | 解決策 |
|------------|--------|
| 学習データを Run に紐付ける | `mlflow.log_input(dataset, context="training")` |
| データの変更を検知する | `dataset.digest`（8文字 MD5）を比較 |
| 複数データセットを記録 | `mlflow.log_inputs([train_ds, val_ds, test_ds], ...)` |
| Delta テーブルのバージョン追跡 | `mlflow.data.load_delta(..., version=42)` |
| S3/GCS のデータを追跡 | `source="s3://..."` でソースを自動解決 |
| データのスキーマを記録 | 自動推論（`schema` フィールドに JSON で保存） |
| 大規模データのメタデータのみ | `MetaDataset` + `HTTPDatasetSource` |

**ポイント**: データと実験結果を紐付けることで「なぜこの精度が出たのか」を後から再現・説明できる。
これがデータ駆動開発の基盤となる MLflow Dataset Tracking の価値。
