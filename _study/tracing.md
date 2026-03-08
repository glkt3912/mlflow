# MLflow Tracing

## 1. 概念（1行サマリー + 設計思想）

Tracing は **OpenTelemetry（OTel）の Span/Trace モデルを MLflow 流に薄くラップ**し、
LLM アプリの入出力・トークン使用量・コストを自動計装する仕組み。
`@mlflow.trace` デコレーターを付けるだけで、関数の実行が Span として記録され Store に保存される。

---

## 2. 全体処理フロー

### 2-1. コンポーネント構成

```mermaid
graph TD
    U["ユーザーコード<br/>@mlflow.trace"] --> F["fluent.py<br/>trace() / start_span()"]
    F --> OT["OpenTelemetry<br/>OTelSpan"]
    OT --> PR["MlflowV3SpanProcessor<br/>processor/mlflow_v3.py"]
    PR --> TM["InMemoryTraceManager<br/>trace_manager.py"]
    PR --> EX["MlflowV3SpanExporter<br/>export/mlflow_v3.py"]
    EX --> TC["TracingClient<br/>tracing/client.py"]
    TC --> ST["AbstractStore<br/>start_trace / log_spans"]
    ST --> FS["FileStore"]
    ST --> SS["SQLAlchemyStore"]
    ST --> RS["RestStore"]
```

### 2-2. `@mlflow.trace` から Store 保存までのフロー

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant F as fluent.py
    participant OT as OpenTelemetry
    participant PR as SpanProcessor
    participant TM as InMemoryTraceManager
    participant EX as SpanExporter
    participant TC as TracingClient
    participant ST as Store

    U->>F: 関数呼び出し（@mlflow.trace 適用済み）
    F->>OT: span = tracer.start_span(name)
    OT->>PR: on_start(otel_span)
    PR->>PR: _start_trace() → TraceInfo 作成
    PR->>TM: register_trace(otel_trace_id, trace_info)
    PR->>TM: register_span(live_span)
    F->>F: span.set_inputs(inputs)
    Note over U,F: 関数本体が実行される
    F->>F: span.set_outputs(outputs)
    F->>OT: span.end()
    OT->>PR: on_end(span)
    PR->>PR: _update_trace_info() (duration/state 更新)
    PR->>EX: export([span])
    EX->>TM: pop_trace(otel_trace_id)
    TM-->>EX: Trace (LiveSpan → Span 変換済み)
    EX->>TC: start_trace(trace.info)
    TC->>ST: store.start_trace(trace_info)
    EX->>TC: _upload_trace_data(trace.info, trace.data)
    TC->>ST: store.log_spans(spans)
```

---

## 3. 実装詳細

### 3-1. デコレーター・Span API (`mlflow/tracing/fluent.py`)

**`@mlflow.trace` デコレーター (fluent.py:88):**

```python
@mlflow.trace(
    name="my_span",            # Span 名（省略時は関数名）
    span_type=SpanType.CHAIN,  # Span タイプ
    attributes={"key": "val"}, # カスタム属性
    output_reducer=None,       # 出力変換関数
    trace_destination=None,    # 保存先（省略時はデフォルト実験）
    sampling_ratio_override=None,
)
def my_function(x, y): ...
```

対応形式:

- 同期関数・非同期関数 (`async def`)
- ジェネレーター関数 (`yield`)
- クラスメソッド・スタティックメソッド

**実行ラップ (`_wrap_function`, fluent.py:272):**

1. `_WrappingContext` を生成（`_wrapping_logic` ジェネレーターをラップ）
2. `start_span()` コンテキストマネージャーで Span 作成
3. `span.set_inputs(inputs)` で引数を記録
4. 関数本体を実行
5. `span.set_outputs(outputs)` で戻り値を記録
6. 例外時は `span.record_exception()` + ERROR ステータス

**その他の主要 API:**

| 関数                        | 行   | 説明                                                           |
| --------------------------- | ---- | -------------------------------------------------------------- |
| `start_span()`              | 491  | コンテキストマネージャーで Span 作成（親子自動リンク）         |
| `start_span_no_context()`   | 589  | グローバルコンテキスト外で Span を作成（分散トレーシング向け） |
| `get_current_active_span()` | 1110 | 現在アクティブな MLflow Span を取得                            |
| `get_trace()`               | 699  | メモリキャッシュ → Store の順で Trace を取得                   |
| `search_traces()`           | —    | Store からフィルタ・ページネーション付きで検索                 |

### 3-2. TracerProvider (`mlflow/tracing/provider.py`)

**`_TracerProviderWrapper` (provider.py:68):** OTel の TracerProvider を MLflow 用に管理するシングルトン。

**2つの動作モード:**

| モード                 | 設定                                       | 説明                                                  |
| ---------------------- | ------------------------------------------ | ----------------------------------------------------- |
| Isolated（デフォルト） | `MLFLOW_USE_DEFAULT_TRACER_PROVIDER=false` | MLflow 専用 TracerProvider。外部 OTel と競合しない    |
| Global                 | `MLFLOW_USE_DEFAULT_TRACER_PROVIDER=true`  | OTel グローバル TracerProvider を共用。外部計装と統合 |

**SpanProcessor 選択ロジック (`_initialize_tracer_provider`, provider.py:421):**

優先順位:

1. `set_destination()` で明示指定された保存先
   - `UCSchemaLocation` → `DatabricksUCTableSpanProcessor`
   - `MlflowExperimentLocation` → `MlflowV3SpanProcessor`
2. OTLP 二重エクスポート設定 (`MLFLOW_TRACE_ENABLE_OTLP_DUAL_EXPORT`)
3. モデルサービング環境（Databricks Inference Table）
4. **デフォルト** → `MlflowV3SpanProcessor`

### 3-3. Span Processor (`mlflow/tracing/processor/`)

**`BaseMlflowSpanProcessor` (`processor/base_mlflow.py:43`):**

```
on_start(otel_span) [63行]
  ├─ ルート Span の場合: _start_trace() → TraceInfo 作成
  ├─ _trace_manager.register_trace(otel_trace_id, trace_info)
  └─ create_mlflow_span() → LiveSpan 作成
     └─ _trace_manager.register_span(live_span)

on_end(span) [94行]
  ├─ メトリクス記録（トークン使用量・コスト）
  ├─ ルート Span の場合: _update_trace_info() で duration/state/入出力を更新
  └─ super().on_end(span) → SpanExporter.export() 呼び出し
```

**`_update_trace_info` (base_mlflow.py:157):** ルート Span 終了時に TraceInfo を更新:

- `execution_duration` (ミリ秒)
- `state` (OK / ERROR)
- `request_preview` / `response_preview`（JSON 要約）
- トークン使用量・コストの集計

**`MlflowV3SpanProcessor._start_trace` (mlflow_v3.py:30):**

```python
# TraceInfo を生成して InMemoryTraceManager に登録
trace_info = TraceInfo(
    trace_id="tr-" + hex(otel_trace_id),   # V3 形式
    trace_location=...,                     # 実験 or UC テーブル
    state=TraceState.IN_PROGRESS,
    metadata={SOURCE_RUN: ..., MODEL_ID: ...},
    tags={TRACE_NAME: span.name},
)
_trace_manager.register_trace(otel_trace_id, trace_info)
```

### 3-4. Span Exporter (`mlflow/tracing/export/mlflow_v3.py`)

**`MlflowV3SpanExporter` (export/mlflow_v3.py:33):**

**`export(spans)` (53行) — 2フェーズエクスポート:**

| フェーズ                        | 処理                                                    |
| ------------------------------- | ------------------------------------------------------- |
| `_export_spans_incrementally()` | 個別 Span を逐次 Store に記録（リアルタイム可視化向け） |
| `_export_traces()`              | ルート Span 終了時に Trace をまとめて保存               |

**`_log_trace` (194行):**

1. `add_size_stats_to_trace_metadata(trace)` — サイズ統計をメタデータに追加
2. `client.start_trace(trace.info)` → Store に Trace エントリ作成
3. `client._upload_trace_data(trace.info, trace.data)` → Span データをアップロード
4. `try_link_prompts_to_trace(...)` → プロンプトバージョンを非同期でリンク

### 3-5. InMemoryTraceManager (`mlflow/tracing/trace_manager.py`)

**シングルトン。Span の生存期間中、Trace をメモリ上で管理する。**

**`_Trace` データクラス (trace_manager.py:20):**

```python
@dataclass
class _Trace:
    info: TraceInfo                        # メタデータ
    span_dict: dict[str, LiveSpan]         # span_id → LiveSpan (可変)
    prompts: list[PromptVersion]           # リンクされたプロンプト
    is_remote_trace: bool                  # 分散トレーシングフラグ
```

**主要メソッド:**

| メソッド           | 行  | 説明                                                        |
| ------------------ | --- | ----------------------------------------------------------- |
| `register_trace()` | 78  | TraceInfo を TTL キャッシュに登録                           |
| `register_span()`  | 95  | Span を対応する Trace に追加                                |
| `pop_trace()`      | 178 | 完了した Trace をメモリから取り出し（LiveSpan → Span 変換） |
| `get_trace()`      | 131 | スレッドセーフなコンテキストマネージャーで Trace を参照     |

**TTL キャッシュ:** 長時間実行される Trace や孤立 Span によるメモリリークを防ぐため。

### 3-6. Span / TraceInfo エンティティ

**`Span` (`mlflow/entities/span.py:93`):** イミュータブル。エクスポート後の最終形態。

```
trace_id, span_id, parent_id
name, span_type (CHAIN / LLM / TOOL / RETRIEVER / EMBEDDING / AGENT / RERANKER / UNKNOWN)
start_time_ns, end_time_ns
inputs, outputs           ← 関数の引数・戻り値（JSON）
status                    ← SpanStatus (OK / ERROR / UNSET)
attributes                ← カスタム属性 + MLflow システム属性
events                    ← 例外イベント・ストリーミングチャンクイベント
```

**`LiveSpan(Span)` (span.py:510):** ミュータブル。Span 実行中のみ使用。

- OTelSpan を内部に保持
- `set_inputs()` / `set_outputs()` / `set_attribute()` / `record_exception()` / `end()` が可変操作

**`TraceInfo` (`mlflow/entities/trace_info.py:20`):**

```
trace_id              ← "tr-{otel_trace_id_hex}" (V3) / "trace:/<loc>/<id>" (V4)
trace_location        ← 実験 or UC テーブルの場所
request_time          ← 開始時刻（ミリ秒）
execution_duration    ← 総実行時間（ミリ秒）
state                 ← IN_PROGRESS / OK / ERROR
request_preview       ← 入力の JSON 要約（切り詰め）
response_preview      ← 出力の JSON 要約（切り詰め）
trace_metadata        ← イミュータブル KV（SOURCE_RUN, MODEL_ID, TOKEN_USAGE, COST）
tags                  ← ミュータブル KV（TRACE_NAME, SPANS_LOCATION, LINKED_PROMPTS）
```

### 3-7. TracingClient (`mlflow/tracing/client.py`)

Store への直接インターフェース。

| メソッド           | 行  | 説明                                                         |
| ------------------ | --- | ------------------------------------------------------------ |
| `start_trace()`    | 79  | Store に TraceInfo を永続化                                  |
| `log_spans()`      | 91  | Span を逐次記録                                              |
| `get_trace()`      | 139 | V4: batch_get_traces（リトライ付き）/ V3: キャッシュ → Store |
| `get_trace_info()` | 123 | TraceInfo のみ取得（キャッシュ → Store）                     |

### 3-8. 主要な属性キー定数 (`mlflow/tracing/constant.py`)

**SpanAttributeKey（Span 属性）:**

| 定数         | 値                       | 説明             |
| ------------ | ------------------------ | ---------------- |
| `REQUEST_ID` | `mlflow.traceRequestId`  | Trace ID         |
| `INPUTS`     | `mlflow.spanInputs`      | 関数引数（JSON） |
| `OUTPUTS`    | `mlflow.spanOutputs`     | 戻り値（JSON）   |
| `SPAN_TYPE`  | `mlflow.spanType`        | Span タイプ      |
| `CHAT_USAGE` | `mlflow.chat.tokenUsage` | トークン数       |
| `LLM_COST`   | `mlflow.llm.cost`        | コスト内訳       |
| `MODEL`      | `mlflow.llm.model`       | モデル名         |

**TraceMetadataKey（Trace メタデータ）:**

| 定数          | 値                        | 説明                   |
| ------------- | ------------------------- | ---------------------- |
| `SOURCE_RUN`  | `mlflow.sourceRun`        | 関連 MLflow Run ID     |
| `MODEL_ID`    | `mlflow.modelId`          | モデル識別子           |
| `TOKEN_USAGE` | `mlflow.trace.tokenUsage` | 全 Span のトークン合計 |
| `COST`        | `mlflow.trace.cost`       | 合計コスト（USD）      |

**TraceTagKey（Trace タグ）:**

| 定数             | 値                           | 説明                                     |
| ---------------- | ---------------------------- | ---------------------------------------- |
| `TRACE_NAME`     | `mlflow.traceName`           | 表示名                                   |
| `SPANS_LOCATION` | `mlflow.trace.spansLocation` | `TRACKING_STORE` or `ARTIFACT_REPO`      |
| `LINKED_PROMPTS` | `mlflow.linkedPrompts`       | リンクされたプロンプトバージョン（JSON） |

---

## 4. 設計の Why

### なぜ OpenTelemetry を使うか

OTel は計装の業界標準であり、`tracer.start_span()` などの低レイヤーを再実装するコストを省ける。
また OTel の Span はそのまま OTLP プロトコルで外部オブザーバビリティツール（Jaeger、Grafana 等）にも転送できる。
MLflow は OTel の上に薄いラッパー（LiveSpan、`REQUEST_ID` 属性）を乗せるだけで、
LLM 特化の属性（inputs/outputs/token usage/cost）を追加している。

### なぜ Isolated モードがデフォルトか

ユーザーが別の OTel 計装（Datadog、New Relic 等）を使っている場合、
MLflow がグローバル TracerProvider を書き換えると既存の計装が破壊される。
デフォルトで Isolated にすることで「付けるだけで動く」体験を保証している。

### なぜ InMemoryTraceManager が必要か

OTel の Span は終了するまで内容を変更できない（ReadableSpan はイミュータブル）。
MLflow は関数実行中に `set_inputs()` / `set_outputs()` を動的に行うため、
`LiveSpan`（ミュータブル）を別途メモリ管理する層が必要になる。
また Span が別スレッド・別コルーチンで終了しても対応する Trace を正しく集約するため。

### なぜ 2フェーズエクスポートか

- **逐次エクスポート（`_export_spans_incrementally`）:** 長時間実行の LLM チェーンでも
  Span を逐次保存することで、実行中の進捗を UI でリアルタイム確認できる。
- **Trace まとめエクスポート（`_export_traces`）:** ルート Span 終了後に TraceInfo（duration/state/集計）
  を確定させ、完全な Trace として保存する。

### なぜ Trace ID が 2形式あるか

- **V3 (`tr-{hex}`):** 既存の MLflow Tracking Server 向け。OTel trace ID を変換。
- **V4 (`trace:/<loc>/<id>`):** Databricks Unity Catalog テーブルへの保存向け。
  ロケーション情報を ID に埋め込むことで、取得時に Store を特定できる。

---

## 5. 障害・エラーハンドリング観点

### Span 実行中の例外

```python
try:
    result = my_function(x)
except Exception as e:
    span.record_exception(e)   # events にスタックトレースを記録
    span.set_status(ERROR)     # SpanStatus を ERROR に
    raise
finally:
    span.end()                 # 必ず Span を終了（エクスポートを保証）
```

### メモリリーク対策（TTL キャッシュ）

`InMemoryTraceManager` の `_traces` は TTL 付きキャッシュ。
`pop_trace()` が呼ばれない（エクスポート失敗・孤立 Span）場合でも自動で削除される。

### エクスポート失敗時

Store への書き込み失敗はサイレントフォールバック（デフォルト）か、
非同期キュー (`async_export_queue.py`) で再試行される。
エクスポートエラーはユーザーの関数実行をブロックしない設計。

### 分散トレーシング（`distributed/`）

マイクロサービス間でのトレースコンテキスト伝播は OTel の `W3C Trace Context` を利用。
`start_span_no_context()` で親 Span を手動指定することで、リモート Span との親子関係を構築できる。

### SQLAlchemyStore のワークスペース対応

Tracing の Trace/Span も `workspace_id` でフィルタリングされる。
`test_sqlalchemy_store_workspace.py` に対応テストが存在する（CLAUDE.md 指示）。

---

## 関連ファイル

- `mlflow/tracing/fluent.py` — `@mlflow.trace`, `start_span()`, `get_trace()`
- `mlflow/tracing/provider.py` — TracerProvider 管理・SpanProcessor 選択
- `mlflow/tracing/processor/base_mlflow.py` — `on_start()`, `on_end()`, `_update_trace_info()`
- `mlflow/tracing/processor/mlflow_v3.py` — `_start_trace()` (TraceInfo 作成)
- `mlflow/tracing/export/mlflow_v3.py` — 2フェーズエクスポート・`_log_trace()`
- `mlflow/tracing/trace_manager.py` — `InMemoryTraceManager`, `_Trace`
- `mlflow/tracing/client.py` — Store へのインターフェース
- `mlflow/tracing/constant.py` — 属性・メタデータ・タグキー定数
- `mlflow/entities/span.py` — `Span`, `LiveSpan`
- `mlflow/entities/trace_info.py` — `TraceInfo`, `TraceLocation`
- `mlflow/entities/trace.py` — `Trace` (TraceInfo + TraceData)
