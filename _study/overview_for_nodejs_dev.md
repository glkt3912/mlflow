# MLflow 全体概要 — Node.js/NestJS 開発者向け

> Python 初学者・NestJS をメインで使っている人が「MLflow って結局何をしているの？」を掴むためのドキュメントです。
> 実装の詳細は他のノートに委ね、ここでは **概念と対応関係** に集中します。

---

## まず「MLflow が解く問題」を理解する

機械学習の開発では次の問題が頻発します：

```
「先週試したモデルの精度が今週より良かったんだけど、
  あのときのパラメーターって何だっけ？」

「本番で使っているモデルって v3 だったっけ v4 だったっけ？」

「同僚が別のマシンで同じコードを動かしたら結果が違う」
```

これは Web 開発で言えば：

- ログを取っていないので「いつ何が起きたか」がわからない
- デプロイしたバージョンを管理していない
- 環境差異（Node バージョン、npm パッケージバージョン）で動作が変わる

MLflow はこれらを解決する **「実験管理・モデル管理プラットフォーム」** です。

---

## MLflow の 4 つの機能

```
┌─────────────────────────────────────────────────────┐
│                    MLflow                           │
│                                                     │
│  1. Tracking     ← 実験ログ（何を試したか記録）     │
│  2. Model Registry ← モデルのバージョン管理         │
│  3. Projects     ← 実行環境のパッケージ化           │
│  4. Serving      ← モデルの API サーバー化          │
└─────────────────────────────────────────────────────┘
```

業務でよく使うのは **1 と 2** です。3・4 は「あると便利」レベルです。

---

## Node.js との対応で理解する

### Tracking — 「構造化ログ + DB」だと思う

NestJS でログを取るとき、こんなことをしますよね：

```typescript
// NestJS
this.logger.log({ event: "training_started", params: { lr: 0.01 } });
this.logger.log({ event: "epoch_done", metrics: { loss: 0.12, acc: 0.91 } });
this.logger.log({ event: "training_done", model_path: "./model.pkl" });
```

MLflow Tracking はこれを **専用 DB 付きで** やります：

```python
# Python (MLflow)
with mlflow.start_run():
    mlflow.log_param("lr", 0.01)          # ← パラメーター（設定値）
    mlflow.log_metric("loss", 0.12)       # ← メトリクス（結果の数値）
    mlflow.log_metric("accuracy", 0.91)
    mlflow.log_artifact("./model.pkl")    # ← ファイル（モデル本体）
```

記録されたデータは Web UI で可視化できます（`mlflow ui` で起動）。

**用語の対応:**

| MLflow 用語 | Node.js で言うと                            |
| ----------- | ------------------------------------------- |
| Experiment  | ログのカテゴリ（例: "user-service のログ"） |
| Run         | 1 回のリクエスト処理（トレースの単位）      |
| Param       | リクエストの input（変わらない設定値）      |
| Metric      | レスポンスの output（計測した数値）         |
| Artifact    | レスポンスで生成したファイル                |

---

### Model Registry — 「npm + Git tag」だと思う

モデルを学習したら、そのモデルをどこかで管理する必要があります。

npm で言えば：

```
npm publish → パッケージが registry に登録される
npm install my-model@3.0.0 → バージョン指定でインストール
```

Git tag で言えば：

```
git tag v1.0.0 → リリース版にタグを付ける
git checkout v1.0.0 → その時点のコードに戻れる
```

MLflow Model Registry はこれをモデル用にやります：

```python
# 学習済みモデルを registry に登録
mlflow.register_model("runs:/abc123/model", "my-classifier")
# → "my-classifier" バージョン 1 として登録される

# バージョン 2 を本番として設定
client.set_registered_model_alias("my-classifier", "production", version=2)

# 本番モデルをロード
model = mlflow.pyfunc.load_model("models:/my-classifier@production")
```

**用語の対応:**

| MLflow 用語           | Node.js で言うと                   |
| --------------------- | ---------------------------------- |
| RegisteredModel       | npm パッケージ名（"express"）      |
| ModelVersion          | パッケージバージョン（"4.18.2"）   |
| Alias（"production"） | npm の dist-tag（"latest"）        |
| Stage（deprecated）   | Git の branch（"main", "staging"） |

---

### Projects — 「Docker Compose + package.json」だと思う

NestJS で「このコードを他の人の環境でも同じように動かしたい」となったら：

```json
// package.json
{
  "scripts": {
    "start": "node dist/main.js",
    "train": "python train.py --lr 0.01"
  },
  "engines": { "node": ">=20" }
}
```

```yaml
# docker-compose.yml
services:
  app:
    image: node:20
    command: npm start
```

MLflow Projects は ML 用のこれです：

```yaml
# MLproject
name: my-ml-project

conda_env: conda.yaml # ← package.json に相当（依存関係）

entry_points:
  main: # ← npm scripts に相当
    parameters:
      lr: { type: float, default: 0.01 }
    command: "python train.py --lr {lr}"
```

```bash
# 実行（ローカル/Databricks/Kubernetes で同じコマンド）
mlflow run . -P lr=0.001
mlflow run . --backend databricks -P lr=0.001
```

---

### Serving — 「Express で REST API 化」だと思う

学習済みモデルを API として公開します：

```bash
# これだけで REST API サーバーが立つ
mlflow models serve -m "models:/my-classifier@production" --port 5001
```

```bash
curl -X POST http://localhost:5001/invocations \
  -H "Content-Type: application/json" \
  -d '{"inputs": [[1.0, 2.0, 3.0]]}'
```

NestJS で言えば `@Controller` + `@Post` を書く代わりに、MLflow がサーバーコードを自動生成してくれるイメージです。

---

## サーバー構成を理解する

「`mlflow server` を起動すると何が動くのか？」が最初の混乱ポイントです。

```
mlflow server --backend-store-uri sqlite:///mlflow.db \
              --default-artifact-root ./artifacts

↓ 起動するもの

┌──────────────────────────────────────────────┐
│  Uvicorn (ASGI サーバー) ← Node.js で言う Fastify/uWS  │
│    │                                          │
│    └─ FastAPI アプリ ← NestJS 本体に相当      │
│         │                                    │
│         └─ Flask アプリ（旧来 API）           │
│              │                               │
│         ┌───┴────────────────────┐           │
│         │  SQLite / PostgreSQL   │ ← DB（実験・Run のメタデータ） │
│         └───────────────────────┘           │
│                                              │
│         ┌───────────────────────┐           │
│         │  ローカル / S3 / GCS  │ ← ストレージ（モデルファイル） │
│         └───────────────────────┘           │
└──────────────────────────────────────────────┘
```

**重要:** MLflow サーバーは「管理 API + UI」のサーバーです。
モデルを実行するサーバーではありません（それは Serving の役割）。

---

## なぜコードが複雑に見えるのか

### 理由 1: 抽象化レイヤーが多い

NestJS も慣れるまで同じ壁がありますよね：

```
NestJS:
  Controller → Service → Repository → TypeORM Entity → DB

MLflow:
  mlflow.log_metric()             ← Fluent API（使いやすい外側）
    → MlflowClient                ← 内部クライアント
    → TrackingServiceClient       ← REST クライアント
    → AbstractStore               ← DB 抽象化
    → SqlAlchemyStore             ← 実際の DB 操作
```

ユーザーとして使う分には `mlflow.log_metric()` だけ知っていれば OK です。
ソースを読むと全レイヤーが見えるので圧倒されます。

### 理由 2: Store パターン（NestJS の Repository パターンと同じ）

```python
# AbstractStore（NestJS の Repository インターフェースに相当）
class AbstractStore:
    def log_metric(self, run_id, metric): ...
    def search_runs(self, experiment_ids): ...

# 実装が複数ある
class FileStore(AbstractStore): ...          # ファイルシステム
class SqlAlchemyStore(AbstractStore): ...    # DB（本番用）
class RestStore(AbstractStore): ...          # リモートサーバー経由
```

NestJS の `@Injectable()` + `@InjectRepository()` と同じ DI パターンです。
切り替えてもコードが変わらないのが目的。

### 理由 3: Python のデコレーターが多用される

NestJS の `@Controller()`, `@Get()`, `@Injectable()` と同じ発想ですが、
MLflow では内部実装でも多用されています：

```python
# NestJS
@Controller('users')
@Injectable()

# MLflow（内部実装）
@autologging_integration("sklearn")  # 設定管理デコレーター
@developer_stable                    # 公開 API 安定性の宣言
```

---

## 最初に覚えるべき 10 個の概念

```
1. Experiment  ← 実験グループ（フォルダのようなもの）
2. Run         ← 1 回の試行（ログの単位）
3. Param       ← 実験の入力（設定値）
4. Metric      ← 実験の結果（数値）
5. Artifact    ← 実験で生成したファイル（モデル等）
6. Tracking Server ← Param/Metric を保存する DB サーバー
7. Artifact Store  ← Artifact を保存するファイルストレージ
8. RegisteredModel ← モデルのパッケージ名
9. ModelVersion    ← モデルのバージョン番号
10. Alias          ← バージョンの別名（"production", "staging"）
```

---

## 典型的な使い方（全体の流れ）

```python
import mlflow
import mlflow.sklearn
from sklearn.linear_model import Ridge

# 1. どの実験に記録するか指定
mlflow.set_experiment("price-prediction")

# 2. Run を開始（NestJS で言う「トランザクション開始」）
with mlflow.start_run(run_name="ridge-alpha-0.5"):

    # 3. パラメーター（入力設定）を記録
    mlflow.log_param("alpha", 0.5)
    mlflow.log_param("max_iter", 1000)

    # 4. 実際の学習
    model = Ridge(alpha=0.5, max_iter=1000)
    model.fit(X_train, y_train)

    # 5. 結果（メトリクス）を記録
    score = model.score(X_test, y_test)
    mlflow.log_metric("r2_score", score)

    # 6. モデルファイルを保存
    mlflow.sklearn.log_model(model, "model")

# 7. 良いモデルを Model Registry に登録
mlflow.register_model("runs:/abc123/model", "price-predictor")

# 8. 本番として設定
client = mlflow.MlflowClient()
client.set_registered_model_alias("price-predictor", "production", version=1)
```

---

## Autologging — 「AOP（アスペクト指向）」だと思う

NestJS で `@UseInterceptors(LoggingInterceptor)` を付けると、
メソッドを変更せずにログを差し込めますよね。

MLflow の autologging はそれを **機械学習フレームワーク** に対してやります：

```python
mlflow.autolog()  # これを一行書くだけ

# 以降、sklearn の fit() が呼ばれると自動でログが記録される
model = Ridge(alpha=0.5)
model.fit(X_train, y_train)  # ← ここで自動的に params と metrics が記録される
```

内部では gorilla というライブラリで `fit()` メソッドを動的に差し替えています
（NestJS の Proxy パターン、または TypeScript の Reflect.metadata に近い）。

---

## Tracing — 「OpenTelemetry」そのもの

LLM（GPT 等）アプリの分散トレーシング機能です。
NestJS で OpenTelemetry を使ったことがあれば、ほぼ同じ概念です：

```python
@mlflow.trace  # ← NestJS の @Span() デコレーターと同じ
def call_llm(prompt: str) -> str:
    response = openai.chat.completions.create(...)
    return response.choices[0].message.content
```

内部は OpenTelemetry の Span/Tracer をラップしており、
OTEL エコシステムの知識がそのまま使えます。

---

## 開発サーバーの起動方法

```bash
# ローカル開発（SQLite + ローカルストレージ）
mlflow server \
  --backend-store-uri sqlite:///mlflow.db \
  --default-artifact-root ./mlruns \
  --port 5000

# UI を開く（別ターミナル不要、上記コマンドでアクセス可能）
open http://localhost:5000
```

NestJS の `npm run start:dev` に相当します。

---

## 混乱しがちなポイント

### Q: `mlflow.log_metric()` と `MlflowClient().log_metric()` の違いは？

`mlflow.log_metric()` は **アクティブな Run に** 記録します（暗黙的）。
`MlflowClient().log_metric(run_id, ...)` は **run_id を明示して** 記録します。

```python
# Fluent API（簡単版、アクティブ Run が必要）
with mlflow.start_run():
    mlflow.log_metric("loss", 0.1)  # ← 現在の Run に記録

# Client API（明示的、バッチ処理や別スレッドから使う）
client = mlflow.MlflowClient()
client.log_metric(run_id="abc123", key="loss", value=0.1, timestamp=..., step=0)
```

NestJS で言えば：

- Fluent API = リクエストスコープの DI（自動でコンテキストを持つ）
- Client API = 手動でコネクションを管理する生の DB クライアント

### Q: Backend Store と Artifact Store の違いは？

```
Backend Store（DB）← 軽量なメタデータ
  Experiment 名、Run ID、Param、Metric、Tag 等
  PostgreSQL / SQLite / MySQL に保存

Artifact Store（ファイルストレージ）← 重いファイル
  学習済みモデル（数 MB〜GB）
  ローカルディスク / S3 / GCS / Azure Blob に保存
```

NestJS で言えば：

- Backend Store = PostgreSQL（テキストデータ）
- Artifact Store = S3/MinIO（画像・動画・大きなファイル）

### Q: なぜ Flask と FastAPI が両方使われているの？

歴史的理由です。
MLflow はもともと Flask で作られていましたが、
async 対応・型安全性のために FastAPI に移行中です。
現在は「FastAPI で受けて Flask にルーティング」という過渡期の構成です。
ユーザーは気にしなくて OK です（REST で叩くだけ）。

---

## 全体のアーキテクチャ図（最終版）

```
あなたのコード（Python スクリプト）
    │
    │ mlflow.log_metric() / mlflow.autolog()
    ▼
Fluent API（mlflow/__init__.py）
    │
    │ ← NestJS の Controller に相当
    ▼
MlflowClient（内部クライアント）
    │
    ├─ HTTP（リモートサーバー）─────────────┐
    │                                       │
    │  TrackingServiceClient                │
    │    ↓ REST API                         │
    ▼                                       ▼
MLflow Server（mlflow server で起動）    ← NestJS アプリ本体
    │
    ├─ Backend Store（DB）← PostgreSQL/SQLite
    │    Experiment, Run, Param, Metric, Tag
    │
    └─ Artifact Store（S3/GCS/ローカル）
         model.pkl, plots.png 等

Model Registry（Backend Store の一部）
    RegisteredModel, ModelVersion, Alias

Serving（別プロセス）
    mlflow models serve → REST API サーバー
```

---

## 次のステップ

MLflow を業務で使うなら、この順で学ぶのがおすすめです：

1. **`tracking.md`** — `log_metric` / `log_param` のフロー（一番使う）
2. **`model_registry.md`** — モデルのバージョン管理
3. **`autologging.md`** — なぜ `fit()` だけでログが取れるのか
4. **`store_sqlalchemy.md`** — DB の中身を知りたくなったとき
5. **`server.md`** — サーバーの仕組みを深く知りたいとき

Projects / Tracing / Artifacts は必要になったときで OK です。
