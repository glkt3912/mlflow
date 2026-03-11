# MLflow LLM トレーシング詳細 — NestJS 開発者向け

> `@mlflow.trace` を使って LLM アプリのコールフローを追跡する実践ガイドです。
> NestJS の OpenTelemetry 統合の知識を起点に解説します。

---

## 概要：なぜ LLM にトレーシングが必要か

Web API のトレーシング（リクエスト → DB → レスポンス）と同様に、
LLM アプリでも **どこで何が起きたか** を可視化する必要があります：

```
ユーザー入力
    │
    ▼
[CHAIN] rag_pipeline()          ← どのステップで時間がかかった？
    ├─ [RETRIEVER] search_docs() ← 何件の文書を取得した？
    ├─ [LLM] generate_answer()  ← どのプロンプトを送った？何トークン使った？
    └─ [TOOL] call_api()        ← 外部 API は何を返した？
```

MLflow Tracing はこのフローを **自動的に記録・可視化** します。
内部は OpenTelemetry（OTel）の Span/Tracer をラップしており、
NestJS で OTel を使った経験があればすぐに理解できます。

---

## OTel との対応関係

| OpenTelemetry | MLflow Tracing | 説明 |
| ------------- | -------------- | ---- |
| `Tracer` | `mlflow.tracing.provider` | Span を生成する |
| `Span` | `LiveSpan` | 処理の一単位 |
| `SpanProcessor` | `BaseMlflowSpanProcessor` | on_start/on_end フック |
| `SpanExporter` | `MlflowV3SpanExporter` | MLflow Server に送信 |
| `TracerProvider` | `_TracerProviderWrapper` | 全体の設定・管理 |
| `context propagation` | `get_tracing_context_headers_for_http_request()` | 分散トレーシング |

---

## SpanType — スパンの種類

**`mlflow/entities/span.py:46`**

```python
class SpanType:
    LLM        = "LLM"         # テキスト補完（旧来の completion API）
    CHAT_MODEL = "CHAT_MODEL"  # チャット補完（messages 形式）
    EMBEDDING  = "EMBEDDING"   # ベクター埋め込み
    RETRIEVER  = "RETRIEVER"   # ベクター検索・文書検索
    RERANKER   = "RERANKER"    # 検索結果の再ランキング
    CHAIN      = "CHAIN"       # 複数ステップの連鎖処理
    AGENT      = "AGENT"       # 自律的に行動するエージェント
    TOOL       = "TOOL"        # エージェントが使うツール
    MEMORY     = "MEMORY"      # 会話履歴・記憶の操作
    PARSER     = "PARSER"      # 構造化出力のパース
    GUARDRAIL  = "GUARDRAIL"   # 入出力の検証・フィルタリング
    EVALUATOR  = "EVALUATOR"   # 品質評価
    WORKFLOW   = "WORKFLOW"    # 業務フロー全体
    TASK       = "TASK"        # 個別タスク
    UNKNOWN    = "UNKNOWN"     # その他（デフォルト）
```

---

## 基本 API

### 1. `@mlflow.trace` — デコレーター（最もシンプル）

**`mlflow/tracing/fluent.py:112`**

```python
import mlflow
from mlflow.entities import SpanType

@mlflow.trace(span_type=SpanType.CHAIN, name="my_pipeline")
def run_pipeline(user_query: str) -> str:
    # 関数の引数が自動的に span の inputs に記録される
    result = process(user_query)
    # 戻り値が自動的に span の outputs に記録される
    return result
```

**対応する関数タイプ:**

```python
# 同期関数
@mlflow.trace
def sync_func(): ...

# 非同期関数
@mlflow.trace
async def async_func(): ...

# ジェネレーター（ストリーミング）
@mlflow.trace(output_reducer=lambda chunks: "".join(chunks))
def stream_func():
    for chunk in llm.stream("..."):
        yield chunk.content

# 非同期ジェネレーター
@mlflow.trace
async def async_stream():
    async for chunk in llm.astream("..."):
        yield chunk.content
```

NestJS で言えば `@Span()` デコレーター（OpenTelemetry NestJS）と同じ発想です。

### 2. `mlflow.start_span()` — コンテキストマネージャー（手動制御）

**`mlflow/tracing/fluent.py:479`**

```python
with mlflow.start_span("retrieval", span_type=SpanType.RETRIEVER) as span:
    span.set_inputs({"query": query, "top_k": 5})
    results = vector_db.search(query, top_k=5)
    span.set_outputs({"num_results": len(results)})
    span.set_attribute("db_name", "my_vector_db")
```

デコレーターが使えない場面（動的な span 名、条件分岐等）で使います。

### 3. `mlflow.get_current_active_span()` — 現在の span を取得

```python
def log_token_usage(usage):
    span = mlflow.get_current_active_span()
    if span:
        span.set_attribute(SpanAttributeKey.CHAT_USAGE, {
            "input_tokens": usage.prompt_tokens,
            "output_tokens": usage.completion_tokens,
            "total_tokens": usage.total_tokens,
        })
```

---

## `LiveSpan` の主要メソッド

**`mlflow/entities/span.py:510`**

```python
span.set_inputs({"query": "...", "context": "..."})  # 入力を記録
span.set_outputs({"answer": "...", "sources": [...]}) # 出力を記録

span.set_attribute("model", "gpt-4o")        # 任意の属性
span.set_attribute("temperature", 0.7)
span.set_attributes({"k": "v", "k2": "v2"}) # まとめて設定

span.set_status("OK")    # SpanStatusCode.OK
span.set_status("ERROR") # SpanStatusCode.ERROR

span.add_event(SpanEvent(name="cache_hit", attributes={"key": "abc"}))
span.record_exception(e) # 例外を記録してステータスを ERROR に

span.end(
    outputs={"result": "..."},
    status="OK",
)
```

---

## スパン属性キー（`SpanAttributeKey`）

**`mlflow/tracing/constant.py:89`**

MLflow が予約している属性キーです。UI での可視化に使われます。

```python
from mlflow.tracing.constant import SpanAttributeKey

# 自動設定されるもの（手動設定不要）
SpanAttributeKey.SPAN_TYPE      # "mlflow.spanType"
SpanAttributeKey.INPUTS         # "mlflow.spanInputs"
SpanAttributeKey.OUTPUTS        # "mlflow.spanOutputs"
SpanAttributeKey.FUNCTION_NAME  # "mlflow.spanFunctionName"

# LLM 関連（手動で設定する）
SpanAttributeKey.MODEL          # "mlflow.llm.model"    ← モデル名
SpanAttributeKey.CHAT_USAGE     # "mlflow.chat.tokenUsage" ← トークン数
SpanAttributeKey.LLM_COST       # "mlflow.llm.cost"     ← コスト（USD）
SpanAttributeKey.CHAT_TOOLS     # "mlflow.chat.tools"   ← ツール定義
```

### トークン使用量の記録

```python
span.set_attribute(SpanAttributeKey.CHAT_USAGE, {
    "input_tokens": 1024,
    "output_tokens": 256,
    "total_tokens": 1280,
    "cache_read_input_tokens": 512,    # Anthropic prompt caching 等
    "cache_creation_input_tokens": 0,
})
```

---

## 自動計装（Auto-instrumentation）

`mlflow.autolog()` や各フレームワーク固有の `autolog()` を呼ぶだけで、
コードを変更せずにトレーシングが有効になります。

### 対応フレームワーク

```python
mlflow.openai.autolog()        # OpenAI SDK
mlflow.anthropic.autolog()     # Anthropic SDK
mlflow.langchain.autolog()     # LangChain
mlflow.llama_index.autolog()   # LlamaIndex
mlflow.dspy.autolog()          # DSPy
mlflow.autolog()               # 上記すべてを一括有効化
```

### OpenAI 自動計装の内部動作

**`mlflow/openai/autolog.py:35`**

```python
mlflow.openai.autolog()

# → gorilla で以下をパッチ:
# ChatCompletions.create()  → SpanType.CHAT_MODEL
# Completions.create()      → SpanType.LLM
# Embeddings.create()       → SpanType.EMBEDDING
# (Async版も同様)

# OpenAI レスポンスから自動記録されるもの:
# - inputs: messages, model, temperature, tools 等
# - outputs: content, finish_reason 等
# - attributes: token usage (usage.prompt_tokens 等)
```

autologging の仕組みは `autologging.md` の gorilla パッチと同じです。

---

## 実践：RAG パイプラインのトレーシング

```python
import mlflow
from mlflow.entities import SpanType

mlflow.set_tracking_uri("http://localhost:5000")
mlflow.set_experiment("rag-chatbot")
mlflow.openai.autolog()  # OpenAI 呼び出しは自動記録

@mlflow.trace(span_type=SpanType.CHAIN, name="rag_pipeline")
def rag_pipeline(user_query: str) -> str:
    docs = retrieve_documents(user_query)
    answer = generate_answer(user_query, docs)
    return answer

@mlflow.trace(span_type=SpanType.RETRIEVER)
def retrieve_documents(query: str) -> list[str]:
    with mlflow.start_span("vector_search") as span:
        span.set_inputs({"query": query, "top_k": 3})
        results = vector_db.search(query, top_k=3)
        span.set_outputs({"num_results": len(results)})
        span.set_attribute("collection", "docs_v2")
    return [r.content for r in results]

@mlflow.trace(span_type=SpanType.LLM)
def generate_answer(query: str, context: list[str]) -> str:
    # openai.autolog() が有効なので、この中の OpenAI 呼び出しは
    # 自動的に子スパン（SpanType.CHAT_MODEL）として記録される
    response = openai.chat.completions.create(
        model="gpt-4o",
        messages=[
            {"role": "system", "content": f"Context:\n{'\n'.join(context)}"},
            {"role": "user", "content": query},
        ],
    )
    return response.choices[0].message.content

# 実行（自動的に Trace が記録される）
answer = rag_pipeline("MLflow とは何ですか？")
```

**記録されるスパン構造:**

```
[CHAIN]    rag_pipeline          inputs={user_query: "..."}
  ├─ [RETRIEVER] retrieve_documents
  │    └─ [UNKNOWN]  vector_search  attributes={collection: "docs_v2"}
  └─ [LLM]       generate_answer
       └─ [CHAT_MODEL] ChatCompletions.create  ← openai.autolog が自動記録
                        attributes={model: "gpt-4o", token_usage: {...}}
```

---

## ストリーミング対応

LLM のストリーミング出力（Server-Sent Events）をトレーシングする例です。

```python
from mlflow.entities import SpanType

@mlflow.trace(
    span_type=SpanType.CHAT_MODEL,
    # 複数の yield 値を最終的な outputs にまとめる関数
    output_reducer=lambda chunks: {"content": "".join(chunks)},
)
def stream_llm(prompt: str):
    for chunk in openai.chat.completions.create(
        model="gpt-4o",
        messages=[{"role": "user", "content": prompt}],
        stream=True,
    ):
        if chunk.choices[0].delta.content:
            yield chunk.choices[0].delta.content

# 使用
for token in stream_llm("Python とは？"):
    print(token, end="", flush=True)
```

---

## 非同期対応（FastAPI との組み合わせ）

```python
from fastapi import FastAPI
import mlflow
from mlflow.entities import SpanType

app = FastAPI()
mlflow.openai.autolog()

@app.post("/chat")
@mlflow.trace(span_type=SpanType.CHAIN)  # ← async 関数に自動対応
async def chat_endpoint(request: ChatRequest) -> ChatResponse:
    # 並列で複数の LLM を呼ぶ場合も正しく親子関係が記録される
    import asyncio
    result_a, result_b = await asyncio.gather(
        call_model_a(request.message),
        call_model_b(request.message),
    )
    return ChatResponse(answer=merge(result_a, result_b))

@mlflow.trace(span_type=SpanType.LLM)
async def call_model_a(message: str) -> str:
    response = await openai_async.chat.completions.create(...)
    return response.choices[0].message.content
```

---

## エラー処理

```python
@mlflow.trace(span_type=SpanType.TOOL)
def call_external_api(endpoint: str) -> dict:
    try:
        response = requests.get(endpoint, timeout=5)
        response.raise_for_status()
        return response.json()
    except requests.Timeout as e:
        # record_exception を呼ぶと:
        # - span にイベントとして記録
        # - span.status が ERROR に設定
        span = mlflow.get_current_active_span()
        if span:
            span.record_exception(e)
            span.set_attribute("endpoint", endpoint)
        raise  # 例外は再 raise する（ユーザーコードを止める）
```

デコレーター使用時は例外が自動的にキャッチされて span に記録されます：

```python
@mlflow.trace
def risky_function():
    raise ValueError("Something went wrong")
    # → span.status = ERROR
    # → span.events に exception が追加される
    # → 例外は呼び出し元に伝播する（autologging と同じ設計）
```

---

## PII フィルター（個人情報マスキング）

**`mlflow/tracing/config.py:63`**

```python
import mlflow.tracing

def mask_sensitive_data(span):
    """パスワード・APIキーをマスク"""
    inputs = span.inputs or {}
    masked = {
        k: "[REDACTED]" if any(s in k.lower() for s in ("password", "token", "key"))
        else v
        for k, v in inputs.items()
    }
    span.set_inputs(masked)

    for attr_key in list(span.attributes or {}):
        if "api_key" in attr_key.lower():
            span.set_attribute(attr_key, "[REDACTED]")

mlflow.tracing.configure(span_processors=[mask_sensitive_data])
```

NestJS で言えば `Interceptor` でリクエスト/レスポンスをフィルタリングするのと同じです。

---

## 分散トレーシング（マイクロサービス間）

NestJS で OpenTelemetry の `traceparent` ヘッダーを伝播するのと全く同じ仕組みです。

### W3C TraceContext 準拠のヘッダー伝播

```python
from mlflow.tracing.distributed import (
    get_tracing_context_headers_for_http_request,
    set_tracing_context_from_http_request_headers,
)

# ─── クライアント側（呼び出し元サービス） ───
@mlflow.trace(span_type=SpanType.AGENT, name="orchestrator")
def orchestrate(query: str):
    # W3C traceparent ヘッダーを生成
    headers = get_tracing_context_headers_for_http_request()
    # {"traceparent": "00-<trace_id>-<span_id>-01"}

    response = requests.post(
        "http://retrieval-service/search",
        json={"query": query},
        headers=headers,  # ← ヘッダーで trace context を伝播
    )
    return response.json()

# ─── サーバー側（呼び出される側サービス） ───
from fastapi import FastAPI, Request

app = FastAPI()

@app.post("/search")
async def search(request: Request, body: SearchRequest):
    headers = dict(request.headers)

    # ヘッダーから trace context を復元して子スパンを作成
    with set_tracing_context_from_http_request_headers(headers):
        with mlflow.start_span("retrieval", span_type=SpanType.RETRIEVER) as span:
            results = do_search(body.query)
            span.set_outputs({"count": len(results)})
            return {"results": results}
```

**記録されるスパン構造（2サービスにまたがる）:**

```
[AGENT] orchestrator        ← サービス A
  └─ [RETRIEVER] retrieval  ← サービス B（同じ Trace ID）
```

### メタデータの付与

```python
# Trace にセッション・ユーザー情報を付与
from mlflow.entities import TraceMetadataKey

with mlflow.start_span("pipeline") as span:
    # Trace 単位のメタデータ（Tracking Server に保存される）
    mlflow.update_current_trace(
        metadata={
            TraceMetadataKey.TRACE_USER: "user_123",
            TraceMetadataKey.TRACE_SESSION: "session_abc",
        },
        tags={"env": "production", "version": "2.1.0"},
    )
```

---

## Trace の内部構造

```
Trace
├── TraceInfo（軽量メタデータ → DB に保存）
│   ├── trace_id: str            # 一意 ID
│   ├── state: TraceState        # OK / ERROR / IN_PROGRESS
│   ├── request_time: int        # 開始時刻（ms）
│   ├── execution_duration: int  # 実行時間（ms）
│   ├── request_preview: str     # 入力のプレビュー（最初の N 文字）
│   ├── response_preview: str    # 出力のプレビュー
│   ├── trace_metadata: dict     # 不変メタデータ（run_id, token_usage 等）
│   └── tags: dict               # 変更可能なタグ
│
└── TraceData（詳細データ → Artifact Store に保存）
    └── spans: list[Span]        # 全スパンのリスト

Span（1つの処理単位）
├── span_id: str
├── trace_id: str
├── parent_id: str | None    # 親スパンの ID
├── name: str                # スパン名
├── span_type: str           # SpanType.*
├── start_time_ns: int
├── end_time_ns: int
├── status: SpanStatus       # OK / ERROR / UNSET
├── inputs: dict | None      # 関数の引数
├── outputs: Any | None      # 関数の戻り値
├── attributes: dict         # カスタム属性
└── events: list[SpanEvent]  # ログイベント（例外等）
```

---

## InMemoryTraceManager — 実行中の状態管理

**`mlflow/tracing/trace_manager.py:54`**

OTel の `on_start` → `on_end` のライフサイクルで Trace を管理するシングルトンです。

```
on_start（スパン開始）
  │
  ├─ ルートスパン: TraceInfo を生成して register_trace()
  └─ 子スパン: 既存 Trace に register_span()

        ↓ 実行中 ↓

on_end（スパン終了）
  │
  ├─ 中間スパン: メトリクス更新のみ
  └─ ルートスパン:
       ├─ pop_trace() で InMemoryTraceManager から取り出す
       └─ MlflowV3SpanExporter.export() → MLflow Server に送信
```

TTL（デフォルト 1 時間、`MLFLOW_TRACE_TIMEOUT_SECONDS` で変更）を超えた Trace は自動削除されます。

---

## MLflow Server へのエクスポートフロー

```
LiveSpan.end()
    │
    ▼
BaseMlflowSpanProcessor.on_end()  ← OTel SpanProcessor
    │ コスト計算、重複排除
    ▼
MlflowV3SpanExporter.export()     ← OTel SpanExporter
    │
    ├─ 途中スパン: POST /ajax-api/2.0/mlflow/traces/{id}/spans
    │                ← インクリメンタルに送信（実験中の可視化用）
    │
    └─ ルートスパン完了時:
         POST /ajax-api/2.0/mlflow/traces
              Body: {TraceInfo + all Spans}
              ← Tracking Server の Backend Store に保存
```

---

## 環境変数による設定

```bash
# Trace のタイムアウト（デフォルト: 3600 秒）
MLFLOW_TRACE_TIMEOUT_SECONDS=1800

# OTel のグローバル provider を使う（デフォルト: False = 独立した provider）
MLFLOW_USE_DEFAULT_TRACER_PROVIDER=false

# デバッグログ
MLFLOW_LOGGING_LEVEL=DEBUG
```

---

## よく使うパターンまとめ

### パターン 1: シンプルな LLM 呼び出し

```python
mlflow.openai.autolog()  # これだけで OpenAI の入出力・トークン数が記録される

@mlflow.trace(span_type=SpanType.CHAIN)
def my_app(user_input: str) -> str:
    return call_llm(user_input)
```

### パターン 2: カスタム属性を詳細に記録

```python
with mlflow.start_span("vector_search", span_type=SpanType.RETRIEVER) as span:
    span.set_inputs({"query": query, "top_k": top_k})
    results = db.search(query, top_k=top_k)
    span.set_outputs({"results": results})
    span.set_attribute("collection_name", "my_collection")
    span.set_attribute("search_algorithm", "cosine_similarity")
```

### パターン 3: エラーと例外の記録

```python
@mlflow.trace(span_type=SpanType.TOOL)
def call_tool(args: dict) -> dict:
    try:
        return external_api(args)
    except APIError as e:
        span = mlflow.get_current_active_span()
        if span:
            span.record_exception(e)
        raise
```

### パターン 4: FastAPI + 分散トレーシング

```python
@app.post("/api/chat")
@mlflow.trace(span_type=SpanType.CHAIN)
async def chat(request: Request, body: ChatRequest):
    # 下流サービスへのヘッダー伝播
    headers = get_tracing_context_headers_for_http_request()
    result = await downstream_service.call(body.query, headers=headers)
    return result
```

### パターン 5: PII マスキング

```python
mlflow.tracing.configure(span_processors=[mask_sensitive_data])
```

---

## ディレクトリ構造

```
mlflow/tracing/
├── fluent.py             # @mlflow.trace / start_span / get_current_active_span
├── provider.py           # TracerProvider の初期化・管理
├── trace_manager.py      # InMemoryTraceManager（実行中の状態キャッシュ）
├── config.py             # configure() / span_processors 設定
├── constant.py           # SpanAttributeKey / TokenUsageKey 定数
├── processor/
│   └── base_mlflow.py    # on_start / on_end フック
├── export/
│   └── mlflow_v3.py      # MLflow Server へのエクスポーター
├── distributed/
│   └── __init__.py       # W3C TraceContext ヘッダー伝播
└── utils/
    └── __init__.py       # capture_function_input_args / dump_span_attribute_value

mlflow/entities/
├── span.py               # LiveSpan / SpanType クラス
├── span_status.py        # SpanStatus / SpanStatusCode
├── span_event.py         # SpanEvent（例外ログ等）
└── trace_info.py         # TraceInfo / TraceMetadataKey

mlflow/openai/autolog.py  # OpenAI 自動計装
```

---

## 関連ドキュメント

- [tracing.md](tracing.md) — MLflow Tracing の内部アーキテクチャ（OTel 実装詳細）
- [overview_for_nodejs_dev.md](overview_for_nodejs_dev.md) — MLflow 全体概要
- [fastapi_mlflow_recipe.md](fastapi_mlflow_recipe.md) — FastAPI との組み合わせ実装
