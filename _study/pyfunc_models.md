# MLflow pyfunc / Model Flavors / ModelSignature — NestJS 開発者向けガイド

## TL;DR

`mlflow.pyfunc` は「どんなフレームワークのモデルも同一 `predict()` API でロードできる統一ラッパー」。
NestJS でいえば **Docker の ENTRYPOINT を統一するコンテナ規約** に相当する。
`mlflow.pyfunc.load_model("models:/name@production")` の一行でどんなモデルも使える。

```
mlflow.pyfunc.load_model("models:/name@production")
        ↓
  MLmodel ファイルを読む
        ↓
  loader_module._load_pyfunc() を呼ぶ
        ↓
  PyFuncModel（統一ラッパー）を返す
        ↓
  model.predict(data)  ← sklearn でも PyTorch でも同じ API
```

---

## NestJS との対応表

| NestJS / Node.js の概念 | MLflow pyfunc の対応 |
|------------------------|---------------------|
| Docker ENTRYPOINT | `loader_module` フィールド |
| `Dockerfile` | `MLmodel` YAML ファイル |
| コンテナイメージ | 保存されたモデルディレクトリ |
| TypeScript インターフェース | `ModelSignature` (入出力スキーマ) |
| `express()` の `app.post('/predict')` | `mlflow models serve` のサーバー |
| `res.json()` のレスポンス型 | `outputs: Schema` |

---

## ディレクトリ構造

```
mlflow/
├── pyfunc/
│   ├── __init__.py      # load_model, save_model, log_model, PyFuncModel
│   ├── model.py         # PythonModel（カスタムモデル基底クラス）
│   └── scoring_server/  # mlflow models serve のサーバー実装
├── models/
│   ├── model.py         # Model クラス（MLmodel ファイル）
│   └── signature.py     # ModelSignature, Schema, ColSpec
├── sklearn/__init__.py  # sklearn フレーバー
├── pytorch/__init__.py  # PyTorch フレーバー
└── transformers/        # HuggingFace Transformers フレーバー
```

---

## MLmodel ファイルの構造

モデルを保存するとディレクトリが作成され、その中に `MLmodel` YAML が生成される。

```yaml
# MLmodel（sklearn モデルの例）
flavors:
  python_function:              # pyfunc フレーバー（必須）
    loader_module: mlflow.sklearn  # どのモジュールでロードするか
    model_path: model.pkl          # データファイルへの相対パス
    predict_fn: predict            # 呼び出すメソッド名
    python_version: 3.10.0
  sklearn:                      # フレームワーク固有フレーバー
    pickled_model: model.pkl
    serialization_format: cloudpickle
    sklearn_version: 1.5.2

signature:
  inputs: '[{"name": "x1", "type": "double"}, {"name": "x2", "type": "double"}]'
  outputs: '[{"name": "prediction", "type": "double"}]'

mlflow_version: 2.x.x
model_uuid: abc123...
utc_time_created: '2024-01-01 00:00:00'
```

```yaml
# カスタム PythonModel の MLmodel
flavors:
  python_function:
    loader_module: mlflow.pyfunc.model   # カスタムモデルのローダー
    python_model: python_model.pkl       # cloudpickle でシリアライズ済み
    cloudpickle_version: 2.2.1
    python_version: 3.10.0
```

---

## load_model の動作フロー

```python
# 1行でどんなモデルもロード
model = mlflow.pyfunc.load_model("models:/my-classifier@production")
```

内部では以下が起きる：

```
1. URI 解決
   "models:/my-classifier@production"
       → Model Registry でエイリアス "production" に対応するバージョンを取得
       → アーティファクトを一時ディレクトリにダウンロード

2. MLmodel YAML 読み込み
   flavors.python_function.loader_module を取得
   例: "mlflow.sklearn"

3. モデル実装をロード
   importlib.import_module("mlflow.sklearn")._load_pyfunc(data_path)
   → pickle ファイルを読み込んで sklearn モデルを復元

4. PyFuncModel ラッパーで包んで返す
   model.predict(data)  で呼び出し可能
```

```python
# mlflow/pyfunc/__init__.py の核心部分
local_path = _download_artifact_from_uri(artifact_uri=model_uri)
model_meta = Model.load(os.path.join(local_path, "MLmodel"))
conf = model_meta.flavors["python_function"]

# ← ここが核心：どんなフレームワークでも同じインターフェースで呼ぶ
model_impl = importlib.import_module(conf["loader_module"])._load_pyfunc(data_path)

return PyFuncModel(model_meta=model_meta, model_impl=model_impl)
```

---

## カスタムモデル（PythonModel）

### 基本パターン

```python
import mlflow
import pandas as pd

class MyTextClassifier(mlflow.pyfunc.PythonModel):

    def load_context(self, context):
        """モデルロード時に1回だけ呼ばれる（重い初期化はここで）"""
        # context.artifacts["model_weights"] でアーティファクトのパスを取得
        import pickle
        with open(context.artifacts["model_weights"], "rb") as f:
            self.model = pickle.load(f)

    def predict(self, context, model_input, params=None):
        """推論（pandas DataFrame や Series が来る）"""
        texts = model_input["text"].tolist()
        return self.model.predict(texts)

# 保存
with mlflow.start_run():
    mlflow.pyfunc.log_model(
        name="classifier",
        python_model=MyTextClassifier(),
        artifacts={
            "model_weights": "path/to/weights.pkl",  # 外部ファイルを紐付け
        },
        pip_requirements=["scikit-learn", "pandas"],
    )
```

### context.artifacts の使い方

```python
# artifacts に登録したファイルは context.artifacts でパスを取得
class MyModel(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        # artifacts dict のキーでローカルパスを取得
        vocab_path = context.artifacts["vocabulary"]
        config_path = context.artifacts["config"]

        with open(vocab_path) as f:
            self.vocab = json.load(f)
        with open(config_path) as f:
            self.config = yaml.load(f)

mlflow.pyfunc.log_model(
    name="model",
    python_model=MyModel(),
    artifacts={
        "vocabulary": "data/vocab.json",   # ローカルファイルパス
        "config": "config/model.yaml",
    },
)
```

### model_config の使い方（ロード時に設定を渡す）

```python
class ConfigurableModel(mlflow.pyfunc.PythonModel):
    def load_context(self, context):
        # model_config はロード時に渡せる設定値
        self.threshold = context.model_config.get("threshold", 0.5)
        self.batch_size = context.model_config.get("batch_size", 32)

    def predict(self, context, model_input, params=None):
        # params はリクエスト時に渡せる動的パラメータ
        temperature = (params or {}).get("temperature", 1.0)
        ...

# ロード時に設定を上書き
model = mlflow.pyfunc.load_model(
    "models:/my-model@production",
    model_config={"threshold": 0.8, "batch_size": 64},
)
```

---

## ModelSignature — 入出力スキーマ定義

TypeScript の型定義に相当する機能。

### infer_signature（自動推論）

```python
import mlflow
import pandas as pd
from sklearn.linear_model import LogisticRegression

X_train = pd.DataFrame({"x1": [1.0, 2.0], "x2": [3.0, 4.0]})
y_train = pd.Series([0, 1])

model = LogisticRegression()
model.fit(X_train, y_train)
predictions = model.predict(X_train)

# 学習データと予測値からスキーマを自動推論
signature = mlflow.models.infer_signature(X_train, predictions)
print(signature)
# inputs: [x1: double, x2: double]
# outputs: [Tensor('int64', (-1,))]

mlflow.sklearn.log_model(model, name="model", signature=signature)
```

### 手動でスキーマを定義

```python
from mlflow.models.signature import ModelSignature
from mlflow.types.schema import Schema, ColSpec, ParamSchema, ParamSpec
from mlflow.types import DataType

# 入力スキーマ
inputs = Schema([
    ColSpec(DataType.string, "text"),
    ColSpec(DataType.double, "confidence_threshold"),
])

# 出力スキーマ
outputs = Schema([
    ColSpec(DataType.string, "label"),
    ColSpec(DataType.double, "score"),
])

# 推論時パラメータスキーマ
params = ParamSchema([
    ParamSpec("temperature", DataType.double, default=0.7),
    ParamSpec("max_tokens",  DataType.long,   default=100),
])

signature = ModelSignature(inputs=inputs, outputs=outputs, params=params)
```

### スキーマの自動検証

```python
model = mlflow.pyfunc.load_model("models:/my-model@production")

# 正しい入力
result = model.predict(pd.DataFrame({"text": ["Hello"], "confidence_threshold": [0.5]}))

# 間違った型 → MlflowException
result = model.predict(pd.DataFrame({"text": [123]}))  # ← string が期待される
```

---

## 組み込みフレーバー一覧

| フレーバー | `log_model` 関数 | 用途 |
|------------|-----------------|------|
| `mlflow.sklearn` | `mlflow.sklearn.log_model(sk_model, ...)` | scikit-learn |
| `mlflow.pytorch` | `mlflow.pytorch.log_model(model, ...)` | PyTorch |
| `mlflow.tensorflow` | `mlflow.tensorflow.log_model(model, ...)` | TensorFlow/Keras |
| `mlflow.transformers` | `mlflow.transformers.log_model(pipeline, ...)` | HuggingFace |
| `mlflow.openai` | `mlflow.openai.log_model(...)` | OpenAI API |
| `mlflow.langchain` | `mlflow.langchain.log_model(chain, ...)` | LangChain |
| `mlflow.pyfunc` | `mlflow.pyfunc.log_model(python_model=..., ...)` | カスタム |

### sklearn の使い方

```python
from sklearn.ensemble import RandomForestClassifier
import mlflow.sklearn

model = RandomForestClassifier()
model.fit(X_train, y_train)

with mlflow.start_run():
    mlflow.sklearn.log_model(
        sk_model=model,
        name="rf-classifier",
        signature=mlflow.models.infer_signature(X_train, model.predict(X_train)),
        input_example=X_train.head(5),  # UI でのプレビュー用
    )

# ロード（sklearn 専用 API）
sk_model = mlflow.sklearn.load_model("models:/rf-classifier@production")

# または pyfunc 統一 API でロード
pyfunc_model = mlflow.pyfunc.load_model("models:/rf-classifier@production")
predictions = pyfunc_model.predict(X_test)  # ← フレームワーク非依存
```

### HuggingFace Transformers の使い方

```python
from transformers import pipeline
import mlflow.transformers

pipe = pipeline("text-classification", model="distilbert-base-uncased-finetuned-sst-2-english")

with mlflow.start_run():
    mlflow.transformers.log_model(
        transformers_model=pipe,
        name="sentiment-model",
    )

# pyfunc として統一ロード
model = mlflow.pyfunc.load_model("models:/sentiment-model@production")
result = model.predict(pd.DataFrame({"inputs": ["I love MLflow!"]}))
```

---

## mlflow models serve — REST API サーバー

モデルを 1 コマンドで HTTP API として公開できる。

```bash
# ローカルパスから起動
mlflow models serve -m "models:/my-model@production" --port 5000

# 環境変数で model_config を渡す
SERVING_MODEL_CONFIG='{"threshold": 0.8}' mlflow models serve -m "models:/my-model@production" --port 5000
```

### エンドポイント仕様

| パス | メソッド | 説明 |
|-----|---------|------|
| `/ping` | GET | ヘルスチェック（200 or 404） |
| `/health` | GET | `/ping` のエイリアス |
| `/version` | GET | MLflow バージョン |
| `/invocations` | POST | 推論（メインエンドポイント） |

### /invocations のリクエスト形式

```bash
# dataframe_split 形式
curl http://localhost:5000/invocations \
  -H "Content-Type: application/json" \
  -d '{"dataframe_split": {"columns": ["x1", "x2"], "data": [[1.0, 3.0], [2.0, 4.0]]}}'

# dataframe_records 形式
curl http://localhost:5000/invocations \
  -H "Content-Type: application/json" \
  -d '{"dataframe_records": [{"x1": 1.0, "x2": 3.0}]}'

# instances 形式（TensorFlow Serving 互換）
curl http://localhost:5000/invocations \
  -H "Content-Type: application/json" \
  -d '{"instances": [[1.0, 3.0], [2.0, 4.0]]}'
```

### NestJS からの呼び出し

```typescript
// mlflow-model.service.ts
@Injectable()
export class MlflowModelService {
  private readonly baseUrl = process.env.MLFLOW_MODEL_SERVER_URL;

  async predict(features: Record<string, number[]>): Promise<number[]> {
    const body = {
      dataframe_split: {
        columns: Object.keys(features),
        data: Object.values(features)[0].map((_, i) =>
          Object.values(features).map(v => v[i])
        ),
      },
    };

    const response = await fetch(`${this.baseUrl}/invocations`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(body),
    });

    const result = await response.json();
    return result.predictions;
  }
}
```

---

## 実践パターン：LLM モデルのカスタムラッパー

```python
class LLMWrapper(mlflow.pyfunc.PythonModel):
    """OpenAI API を MLflow モデルとしてラップ"""

    def load_context(self, context):
        import openai
        self.client = openai.OpenAI(api_key=os.environ["OPENAI_API_KEY"])
        self.system_prompt = context.model_config.get("system_prompt", "You are helpful.")

    def predict(self, context, model_input, params=None):
        results = []
        for _, row in model_input.iterrows():
            response = self.client.chat.completions.create(
                model=params.get("model", "gpt-4o-mini") if params else "gpt-4o-mini",
                messages=[
                    {"role": "system", "content": self.system_prompt},
                    {"role": "user",   "content": row["user_message"]},
                ],
            )
            results.append(response.choices[0].message.content)
        return pd.Series(results)

# 保存
with mlflow.start_run():
    signature = mlflow.models.infer_signature(
        model_input=pd.DataFrame({"user_message": ["Hello"]}),
        model_output=pd.Series(["Hello!"]),
        params={"model": "gpt-4o-mini"},
    )
    mlflow.pyfunc.log_model(
        name="llm-wrapper",
        python_model=LLMWrapper(),
        model_config={"system_prompt": "You are a helpful assistant."},
        signature=signature,
        pip_requirements=["openai", "pandas"],
    )

# 使用
model = mlflow.pyfunc.load_model("models:/llm-wrapper@production")
result = model.predict(
    pd.DataFrame({"user_message": ["What is MLflow?"]}),
    params={"model": "gpt-4o"},
)
```

---

## まとめ

| ユースケース | 解決策 |
|------------|--------|
| どんなモデルも同一 API でロード | `mlflow.pyfunc.load_model("models:/name@alias")` |
| カスタム推論ロジック | `class MyModel(mlflow.pyfunc.PythonModel)` |
| 入出力スキーマ定義 | `ModelSignature` + `infer_signature()` |
| HTTP API として公開 | `mlflow models serve -m models:/name@production` |
| 入力バリデーション | Signature があれば自動検証される |
| モデルの外部ファイル紐付け | `artifacts` 引数で辞書として渡す |

**ポイント**: sklearn, PyTorch, HuggingFace, カスタム Python コード、どれも
`model.predict(data)` という**同じインターフェース**で呼べる。これが pyfunc の価値。
