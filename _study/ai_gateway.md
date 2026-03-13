# MLflow AI Gateway — NestJS 開発者向けガイド

## TL;DR

MLflow AI Gateway は「複数の LLM プロバイダーを 1 つの OpenAI 互換 API に統一するリバースプロキシ」。
NestJS でいえば **Kong / AWS API Gateway** に相当し、config.yaml でルーティングを宣言するだけで
コスト追跡・レート制限・プロバイダー切り替えが自動化される。

```
NestJS App
    │  POST /v1/chat/completions
    ▼
[MLflow AI Gateway :5000]   ← config.yaml でルーティング
    ├─ OpenAI   gpt-4o
    ├─ Anthropic claude-3
    └─ AWS Bedrock
```

---

## NestJS との対応表

| NestJS / Node.js の概念 | MLflow AI Gateway の対応 |
|------------------------|-------------------------|
| Kong / AWS API Gateway | AI Gateway サーバー本体 |
| `nginx.conf` のルーティング | `config.yaml` の `endpoints` |
| サービスディスカバリー | `provider` フィールドで宣言 |
| レート制限ミドルウェア | `limit.calls / renewal_period` |
| ロードバランサー (重み付き) | `routes` のトラフィック分割 |
| 環境変数 `process.env.API_KEY` | `$OPENAI_API_KEY` 記法 |

---

## ディレクトリ構造

```
mlflow/gateway/
├── app.py              # FastAPI アプリ本体（動的ルート登録）
├── config.py           # 設定スキーマ（Pydantic）
├── provider_registry.py # プロバイダー登録システム
├── providers/
│   ├── base.py         # BaseProvider（全プロバイダーの親クラス）
│   ├── openai.py       # OpenAI プロバイダー
│   ├── anthropic.py    # Anthropic プロバイダー
│   ├── bedrock.py      # AWS Bedrock プロバイダー
│   ├── gemini.py       # Google Gemini プロバイダー
│   ├── litellm.py      # LiteLLM（100+ LLM対応）
│   └── ...             # 他 10+ プロバイダー
├── schemas/
│   ├── chat.py         # OpenAI 互換チャット API スキーマ
│   ├── completions.py  # テキスト補完 API スキーマ
│   └── embeddings.py   # 埋め込み API スキーマ
└── budget_tracker/
    └── in_memory.py    # インメモリコスト追跡
```

---

## クイックスタート

### 1. インストール・起動

```bash
pip install "mlflow[gateway]"

# config.yaml を作成して起動
mlflow gateway start --config-path config.yaml --port 5000
```

### 2. config.yaml の基本構造

```yaml
# config.yaml
endpoints:
  - name: chat            # エンドポイント名（URLに使用）
    endpoint_type: llm/v1/chat
    model:
      provider: openai
      name: gpt-4o-mini
      config:
        openai_api_key: $OPENAI_API_KEY   # 環境変数参照
    limit:
      renewal_period: minute
      calls: 10             # 1分間に10リクエストまで
```

---

## 対応プロバイダー一覧

```python
# mlflow/gateway/config.py より
class Provider(str, Enum):
    OPENAI = "openai"                      # ✓ Chat/Completions/Embeddings
    ANTHROPIC = "anthropic"               # ✓ Chat/Completions
    COHERE = "cohere"                     # ✓ Chat/Completions/Embeddings
    AI21LABS = "ai21labs"                 # ✓ Completions/Embeddings
    GEMINI = "gemini"                     # ✓ Chat
    BEDROCK = "amazon-bedrock"            # ✓ Chat/Completions
    MISTRAL = "mistral"                   # ✓ Chat/Completions
    TOGETHERAI = "togetherai"             # ✓ Chat/Completions/Embeddings
    LITELLM = "litellm"                   # ✓ 100+ LLMに対応するプロキシ
    MLFLOW_MODEL_SERVING = "mlflow-model-serving"  # 自前モデル
    HUGGINGFACE_TEXT_GENERATION_INFERENCE = "huggingface-text-generation-inference"
```

---

## エンドポイント仕様

### OpenAI 互換エンドポイント（推奨）

```
POST /v1/chat/completions   # model フィールドに endpoint_name を指定
POST /v1/completions
POST /v1/embeddings
```

```bash
# model フィールドに config.yaml の endpoint name を指定
curl http://localhost:5000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "chat",           # ← config.yaml の endpoints[].name
    "messages": [{"role": "user", "content": "Hello"}]
  }'
```

### Gateway 専用エンドポイント

```
POST /gateway/{endpoint_name}/invocations   # Gateway 固有パス
GET  /api/3.0/gateway/endpoint              # エンドポイント一覧
GET  /health                                # ヘルスチェック
GET  /docs                                  # Swagger UI
```

### NestJS からの呼び出し

```typescript
// NestJS から AI Gateway を呼ぶ（OpenAI SDK を使用）
import OpenAI from 'openai';

const openai = new OpenAI({
  apiKey: 'dummy',           // Gateway は API キー不要（config.yaml で管理）
  baseURL: 'http://localhost:5000/v1',
});

const response = await openai.chat.completions.create({
  model: 'chat',             // config.yaml の endpoint name
  messages: [{ role: 'user', content: 'Hello' }],
});
```

---

## 設定例集

### マルチプロバイダー設定

```yaml
endpoints:
  # OpenAI
  - name: openai-chat
    endpoint_type: llm/v1/chat
    model:
      provider: openai
      name: gpt-4o
      config:
        openai_api_key: $OPENAI_API_KEY

  # Anthropic
  - name: claude-chat
    endpoint_type: llm/v1/chat
    model:
      provider: anthropic
      name: claude-3-5-sonnet-20241022
      config:
        anthropic_api_key: $ANTHROPIC_API_KEY

  # AWS Bedrock
  - name: bedrock-chat
    endpoint_type: llm/v1/chat
    model:
      provider: amazon-bedrock
      name: amazon.nova-pro-v1:0
      config:
        aws_config:
          aws_region: us-east-1
          aws_access_key_id: $AWS_ACCESS_KEY_ID
          aws_secret_access_key: $AWS_SECRET_ACCESS_KEY

  # 埋め込みベクトル
  - name: embeddings
    endpoint_type: llm/v1/embeddings
    model:
      provider: openai
      name: text-embedding-3-small
      config:
        openai_api_key: $OPENAI_API_KEY
```

### Azure OpenAI 設定

```yaml
endpoints:
  - name: azure-chat
    endpoint_type: llm/v1/chat
    model:
      provider: openai
      name: gpt-4o
      config:
        openai_api_type: azure
        openai_api_key: $AZURE_OPENAI_API_KEY
        openai_deployment_name: my-gpt4o-deployment
        openai_api_base: https://my-resource.openai.azure.com/
        openai_api_version: "2024-02-01"
```

### レート制限付き設定

```yaml
endpoints:
  - name: chat
    endpoint_type: llm/v1/chat
    model:
      provider: openai
      name: gpt-4o-mini
      config:
        openai_api_key: $OPENAI_API_KEY
    limit:
      renewal_period: minute   # "minute" / "hour" / "day"
      calls: 10                # 期間内の最大リクエスト数
```

---

## トラフィック分割（A/B テスト）

`routes` セクションで複数エンドポイントへのトラフィックを重み付き分割できる。

```yaml
endpoints:
  - name: openai-gpt4
    endpoint_type: llm/v1/chat
    model:
      provider: openai
      name: gpt-4o
      config:
        openai_api_key: $OPENAI_API_KEY

  - name: anthropic-claude
    endpoint_type: llm/v1/chat
    model:
      provider: anthropic
      name: claude-3-5-sonnet-20241022
      config:
        anthropic_api_key: $ANTHROPIC_API_KEY

routes:
  - name: ab-test-chat       # この名前で /gateway/ab-test-chat/invocations にアクセス
    task_type: llm/v1/chat
    routing_strategy: TRAFFIC_SPLIT
    destinations:
      - name: openai-gpt4
        traffic_percentage: 70   # 70% を GPT-4 へ
      - name: anthropic-claude
        traffic_percentage: 30   # 30% を Claude へ
```

**内部実装 (`mlflow/gateway/providers/base.py`):**

```python
class TrafficRouteProvider(BaseProvider):
    """重み付きランダム選択でプロバイダーを選ぶ"""
    _weights: np.array  # 正規化された重み配列

    def _get_provider(self):
        # np.random.choice で確率的に選択
        chosen_index = np.random.choice(self._indices, p=self._weights)
        return self._providers[chosen_index]
```

---

## FastAPI アプリの内部構造

### 動的ルート登録の仕組み

```python
# mlflow/gateway/app.py

class GatewayAPI(FastAPI):
    """カスタム FastAPI サブクラス"""

    def __init__(self, config: GatewayConfig, limiter: Limiter):
        self.dynamic_endpoints: dict[str, EndpointConfig] = {}
        self.traffic_routes: dict[str, TrafficRouteConfig] = {}

        # config.yaml の各エンドポイントに FastAPI ルートを動的登録
        for name in self.dynamic_endpoints.keys() | self.traffic_routes.keys():
            self.add_api_route(
                path=f"/gateway/{name}/invocations",
                endpoint=_get_endpoint_handler(self, name, limiter, "gateway"),
                methods=["POST"],
            )
```

### エンドポイントハンドラーの生成

```python
# エンドポイント型に応じたハンドラーファクトリー
endpoint_type_to_factory = {
    "llm/v1/chat":        _create_chat_endpoint,
    "llm/v1/completions": _create_completions_endpoint,
    "llm/v1/embeddings":  _create_embeddings_endpoint,
}

def _create_chat_endpoint(prov: Provider):
    @translate_http_exception  # AIGatewayException → HTTPException に変換
    async def _chat(request: Request, payload: chat.RequestPayload):
        if payload.stream:
            return await make_streaming_response(prov.chat_stream(payload))
        else:
            return await prov.chat(payload)
    return _chat

def _get_endpoint_handler(gateway_api, name, limiter, key):
    provider, endpoint_type = gateway_api._get_provider_by_name(name)
    factory = endpoint_type_to_factory[endpoint_type]

    # レート制限が設定されていれば SlowAPI でラップ
    if limit := gateway_api.dynamic_endpoints[name].limit:
        return limiter.limit(f"{limit.calls}/{limit.renewal_period}")(factory(provider))
    else:
        return factory(provider)
```

---

## カスタムプロバイダーの作成

Python のエントリーポイント機能でプラグインとして拡張できる。

```python
from mlflow.gateway.providers.base import BaseProvider
from mlflow.gateway.schemas import chat

class MyCustomProvider(BaseProvider):
    NAME = "my-custom-llm"
    SUPPORTED_ROUTE_TYPES = ("llm/v1/chat",)

    async def _chat(self, payload: chat.RequestPayload) -> chat.ResponsePayload:
        # カスタム実装
        response = await self._call_my_api(payload.messages)
        return chat.ResponsePayload(
            id="custom-001",
            model=self.config.model_name,
            choices=[chat.ChatChoice(
                index=0,
                message=chat.ResponseMessage(role="assistant", content=response),
                finish_reason="stop",
            )],
        )
```

```toml
# pyproject.toml でエントリーポイント登録
[project.entry-points."mlflow.gateway.providers"]
my-custom-llm = "my_package.provider:MyCustomProvider"
```

---

## MLflow Tracing との統合

AI Gateway は自動的にリクエストを MLflow Tracing に記録する。

```
Trace
└── gateway/chat  (スパン)
    └── provider/openai/gpt-4o  (スパン)
        ├── input: messages
        ├── output: response
        └── attributes:
            ├── token_count.prompt: 15
            ├── token_count.completion: 42
            └── token_count.total: 57
```

```python
# トレーシングを有効化してリクエスト送信
import mlflow
mlflow.set_tracking_uri("http://localhost:5001")

import openai
openai.api_base = "http://localhost:5000/v1"
# 以降のリクエストは自動的にトレース記録される
```

---

## 環境変数・設定

```bash
# ゲートウェイ設定ファイルパス
export MLFLOW_GATEWAY_CONFIG=/path/to/config.yaml

# レート制限ストレージ（分散環境では Redis を指定）
export MLFLOW_GATEWAY_RATE_LIMITS_STORAGE_URI=redis://localhost:6379

# API キーをファイルから読み込む（Kubernetes Secrets 対応）
export MLFLOW_GATEWAY_RESOLVE_API_KEY_FROM_FILE=true

# Python クライアントからゲートウェイ URI を設定
import mlflow
mlflow.gateway.set_gateway_uri("http://localhost:5000")
uri = mlflow.gateway.get_gateway_uri()
```

---

## NestJS アプリへの組み込みパターン

```typescript
// gateway.service.ts
import OpenAI from 'openai';
import { Injectable } from '@nestjs/common';

@Injectable()
export class GatewayService {
  private readonly client: OpenAI;

  constructor() {
    this.client = new OpenAI({
      apiKey: 'dummy',
      baseURL: process.env.MLFLOW_GATEWAY_URL + '/v1',
    });
  }

  async chat(messages: OpenAI.ChatCompletionMessageParam[]): Promise<string> {
    const response = await this.client.chat.completions.create({
      model: process.env.CHAT_ENDPOINT_NAME ?? 'chat',  // config.yaml の name
      messages,
    });
    return response.choices[0].message.content ?? '';
  }

  async embed(text: string): Promise<number[]> {
    const response = await this.client.embeddings.create({
      model: 'embeddings',   // config.yaml の embeddings endpoint name
      input: text,
    });
    return response.data[0].embedding;
  }
}
```

```typescript
// 環境別のプロバイダー切り替えは config.yaml だけで対応
// NestJS のコードを変更せず、config.yaml の provider を変えるだけ
// development: provider: openai, name: gpt-4o-mini
// production:  provider: openai, name: gpt-4o
// staging:     provider: anthropic, name: claude-3-haiku
```

---

## まとめ

| ユースケース | 解決策 |
|------------|--------|
| 複数プロバイダーを統一 API で扱いたい | `config.yaml` に複数エンドポイントを定義 |
| プロバイダーを切り替えたい | `config.yaml` の `provider` を変更するだけ |
| コスト超過を防ぎたい | `limit.calls` でレート制限 |
| A/B テストをしたい | `routes` でトラフィック分割 |
| Azure/AWS に移行したい | endpoint の provider を変更するだけ |
| NestJS から呼びたい | OpenAI SDK の `baseURL` を変更するだけ |

**ポイント**: NestJS のコードは変更せず、`config.yaml` だけで LLM プロバイダーを管理できる。
これが AI Gateway の最大の価値。
