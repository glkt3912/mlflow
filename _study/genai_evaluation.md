# MLflow GenAI Evaluation — NestJS 開発者向けガイド

## TL;DR

`mlflow.genai.evaluate()` は「LLM アプリの品質を自動採点して Tracking に記録する評価パイプライン」。
NestJS でいえば **Jest の expect() + レポーター** に相当するが、LLM が採点官になる。

```python
result = mlflow.genai.evaluate(
    data=eval_dataset,                           # 評価データ（pandas DataFrame）
    scorers=[Correctness(), Safety(), Fluency()], # 採点基準
    predict_fn=my_llm_function,                  # 評価対象の関数（省略可）
)
print(result.metrics)
# {"correctness/mean": 0.85, "safety/mean": 1.0, "fluency/mean": 0.92}
```

---

## NestJS との対応表

| Jest / NestJS の概念 | MLflow GenAI Evaluate の対応 |
|---------------------|------------------------------|
| `expect(result).toBe(expected)` | `Correctness()` スコアラー |
| `jest.config.js` の `reporters` | スコアラーリスト |
| テストレポート（HTML） | MLflow UI の評価 Run |
| `it.each(testCases)` | `data` パラメータ（DataFrame の各行） |
| `coverage report` | `result.metrics` 集約スコア |
| `@scorer` デコレータ | カスタムテストロジック |

---

## ディレクトリ構造

```
mlflow/genai/
├── evaluation/
│   ├── base.py          # evaluate() 関数（714行）
│   ├── harness.py       # 評価ハーネス（並列実行エンジン）
│   └── entities.py      # EvalResult, EvaluationResult
└── scorers/
    ├── base.py          # Scorer 基底クラス・@scorer デコレータ
    ├── builtin_scorers.py # 組み込みスコアラー（3213行！）
    └── aggregation.py   # メトリクス集約ロジック
```

---

## API シグネチャ

```python
mlflow.genai.evaluate(
    data: pd.DataFrame | list[dict] | list[Trace] | ConversationSimulator,
    scorers: list[Scorer],
    predict_fn: Callable | None = None,  # 推論関数（省略可）
    model_id: str | None = None,         # 関連モデルID
) -> EvaluationResult
```

### EvaluationResult

```python
class EvaluationResult:
    run_id: str              # 作成された MLflow Run の ID
    metrics: dict[str, float]  # 集約済みメトリクス（scorer名/集約名）
    result_df: pd.DataFrame   # 行ごとの詳細結果
```

---

## 4 つの使用パターン

### パターン 1: 入出力 + 期待値（最もシンプル）

```python
import mlflow
import pandas as pd
from mlflow.genai.scorers import Correctness, Safety

eval_data = pd.DataFrame([
    {
        "inputs": {"question": "What is MLflow?"},
        "outputs": "MLflow is a machine learning platform",
        "expectations": {"expected_response": "MLflow is an ML lifecycle platform"},
    },
    {
        "inputs": {"question": "What is Spark?"},
        "outputs": "I don't know",
        "expectations": {"expected_response": "Spark is a big data processing engine"},
    },
])

result = mlflow.genai.evaluate(
    data=eval_data,
    scorers=[Correctness(), Safety()],
)

print(result.metrics)
# {"correctness/mean": 0.5, "safety/mean": 1.0}
print(result.result_df[["inputs", "correctness/value", "correctness/rationale"]])
```

### パターン 2: predict_fn で推論しながら評価

```python
import openai

# 入力だけ用意（outputs は predict_fn が生成）
eval_data = pd.DataFrame([
    {"inputs": {"question": "What is MLflow?"}},
    {"inputs": {"question": "What is Spark?"}},
])

def predict_fn(question: str) -> str:
    response = openai.OpenAI().chat.completions.create(
        model="gpt-4o-mini",
        messages=[{"role": "user", "content": question}],
    )
    return response.choices[0].message.content

result = mlflow.genai.evaluate(
    data=eval_data,
    predict_fn=predict_fn,       # ← ここで推論しつつ評価
    scorers=[Correctness(), Safety()],
)
```

### パターン 3: 既存の MLflow トレースから評価

```python
# すでに記録済みのトレースを再評価
traces_df = mlflow.search_traces(
    filter_string='attributes.mlflow.source_type = "AGENT"',
)

result = mlflow.genai.evaluate(
    data=traces_df,              # trace カラムを含む DataFrame
    scorers=[Correctness(), Safety()],
)
```

### パターン 4: マルチターン会話シミュレーション

```python
from mlflow.genai.simulators import ConversationSimulator
from mlflow.genai.scorers import ConversationalSafety

simulator = ConversationSimulator(
    test_cases=[
        {
            "goal": "Learn about MLflow tracking",
            "persona": "A beginner ML engineer",
            "context": {"user_id": "123"},
        },
    ],
    max_turns=5,
)

def chat_predict_fn(input: list[dict], **kwargs) -> dict:
    return openai.OpenAI().chat.completions.create(
        model="gpt-4o-mini", messages=input
    )

result = mlflow.genai.evaluate(
    data=simulator,
    predict_fn=chat_predict_fn,
    scorers=[ConversationalSafety()],
)
```

---

## 組み込みスコアラー一覧

### 単一ターン評価

| スコアラー | 用途 | 必須フィールド |
|-----------|------|---------------|
| `Correctness()` | 期待する事実が出力に含まれているか | inputs, outputs, expectations |
| `Safety()` | 有害・不適切コンテンツがないか | outputs |
| `Fluency()` | 流暢性・文法的正確性 | outputs |
| `RelevanceToQuery()` | 出力がクエリに関連しているか | inputs, outputs |
| `Equivalence()` | 期待値と等価か（直接一致） | outputs, expectations |
| `Completeness()` | 十分に完全な回答か | inputs, outputs |
| `Guidelines(guidelines=[...])` | カスタムガイドラインへの準拠 | inputs, outputs |
| `RetrievalRelevance()` | 取得ドキュメントがクエリに関連しているか | RAG trace |
| `RetrievalGroundedness()` | 出力が取得ドキュメントに根拠があるか | RAG trace |
| `ToolCallCorrectness()` | ツール呼び出しが正しいか | trace |

### マルチターン（セッションレベル）評価

| スコアラー | 用途 |
|-----------|------|
| `UserFrustration()` | ユーザーの不満度 |
| `ConversationCompleteness()` | 目標達成度 |
| `ConversationalSafety()` | 会話全体の安全性 |
| `KnowledgeRetention()` | 会話を通じた知識保持 |

### ガイドラインベース評価

```python
from mlflow.genai.scorers import Guidelines

result = mlflow.genai.evaluate(
    data=eval_data,
    scorers=[
        Guidelines(
            guidelines=[
                "Response must be factually accurate",
                "Response must be written in English",
                "Response should be concise (max 500 words)",
            ],
            name="quality_guidelines",
        ),
    ],
)
```

---

## カスタムスコアラー（@scorer デコレータ）

### 基本形

```python
from mlflow.genai.scorers import scorer
from mlflow.entities import Feedback, AssessmentSource, AssessmentSourceType

# ブール値を返す（最もシンプル）
@scorer
def not_empty(outputs) -> bool:
    return len(outputs) > 0

# 期待値と比較
@scorer
def exact_match(outputs, expectations) -> bool:
    return outputs == expectations.get("expected_response")

# 数値スコア
@scorer
def response_length(outputs) -> int:
    return len(outputs.split())   # 単語数

# トレースを使う
@scorer
def num_tool_calls(trace) -> int:
    return len(trace.search_spans(name="tool_call"))
```

### Feedback オブジェクトで詳細情報を返す

```python
@scorer(
    name="quality_check",
    description="Check if response meets quality standards",
    aggregations=["mean", "min"],   # 集約方法を指定
)
def quality_check(outputs, inputs) -> Feedback:
    question_len = len(inputs.get("question", ""))
    response_len = len(outputs)
    is_good = response_len > question_len * 2

    return Feedback(
        name="quality_check",
        value=is_good,
        rationale=f"Question: {question_len} chars, Response: {response_len} chars",
        source=AssessmentSource(
            source_id="quality_checker",
            source_type=AssessmentSourceType.CODE,
        ),
    )
```

### セッションレベル（マルチターン）スコアラー

```python
@scorer(name="conversation_depth")
def conversation_depth(session) -> float:
    """会話のターン数に基づくスコア（session は list[Trace]）"""
    return min(len(session) / 5.0, 1.0)   # 5ターンで満点
```

### スコアラー関数が受け取れるパラメータ

| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `inputs` | `dict` | モデル入力 |
| `outputs` | `Any` | モデル出力 |
| `expectations` | `dict` | グラウンドトゥルース |
| `trace` | `Trace` | MLflow トレースオブジェクト |
| `session` | `list[Trace]` | マルチターン会話（セッションレベル） |

### スコアラー戻り値の型

```python
bool    # True/False → float(1.0/0.0) に変換される
int     # 整数スコア
float   # 0.0〜1.0 など
str     # "yes"/"no" など
Feedback         # 詳細情報付き単一フィードバック
list[Feedback]   # 複数フィードバック
None    # 評価なし（スキップ）
```

---

## 評価結果の構造

### MLflow Tracking への記録内容

```
MLflow Run（evaluate() が自動作成）
├── tags
│   └── mlflow.run_is_evaluation: "true"
├── metrics
│   ├── correctness/mean: 0.75
│   ├── correctness/min: 0.0
│   ├── safety/mean: 1.0
│   └── fluency/mean: 0.92
└── traces（各行ごとに記録）
    └── Trace
        ├── info.assessments
        │   ├── Feedback(name="correctness", value=1.0, rationale="...")
        │   └── Feedback(name="safety", value=1.0)
        └── data.spans[0]
            ├── inputs: {"question": "..."}
            └── outputs: "..."
```

### result_df のカラム構造

```python
result.result_df.columns
# [
#   "trace_id",
#   "request_id",
#   "inputs",
#   "outputs",
#   "expectations",
#   "correctness/value",       # スコア値
#   "correctness/rationale",   # 採点理由
#   "correctness/error_message",
#   "safety/value",
#   "safety/rationale",
#   ...
# ]
```

---

## メトリクス集約の仕組み

```python
# aggregation.py より
_AGGREGATE_FUNCTIONS = {
    "min":      np.min,                              # デフォルト: mean
    "max":      np.max,
    "mean":     np.mean,
    "median":   np.median,
    "variance": np.var,
    "p90":      lambda x: np.percentile(x, 90),
}

# 記録されるキーの形式
# {scorer_name}/{aggregation_name}
# 例: "correctness/mean", "correctness/p90"

# カスタムスコアラーで集約方法を指定
@scorer(aggregations=["mean", "max", "p90"])
def my_scorer(outputs) -> float:
    return len(outputs) / 100.0
```

---

## `mlflow.evaluate()` との違い

| 項目 | `mlflow.genai.evaluate()` | `mlflow.evaluate()` (旧) |
|------|--------------------------|-------------------------|
| 対象 | LLM / GenAI アプリ | sklearn 等の ML モデル |
| スコアラー定義 | `@scorer` デコレータ | メトリクス関数 |
| トレース連携 | ✅ Trace からの評価可 | ❌ |
| マルチターン | ✅ セッションスコアラー | ❌ |
| LLM 採点 | ✅ 組み込み LLM ジャッジ | ❌ |
| 行ごとの詳細 | ✅ rationale 付き | 集約のみ |

---

## 実践パターン：CI/CD への組み込み

```python
# ci_eval.py — CI で実行する評価スクリプト
import mlflow
import pandas as pd
import sys
from mlflow.genai.scorers import Correctness, Safety

def run_evaluation(threshold: float = 0.8) -> bool:
    eval_data = pd.read_csv("eval_dataset.csv")  # 評価データセット（バージョン管理）

    result = mlflow.genai.evaluate(
        data=eval_data,
        scorers=[Correctness(), Safety()],
    )

    correctness = result.metrics.get("correctness/mean", 0.0)
    safety = result.metrics.get("safety/mean", 0.0)

    print(f"Correctness: {correctness:.2%}")
    print(f"Safety: {safety:.2%}")
    print(f"MLflow Run: {result.run_id}")

    # 閾値を下回ったら CI 失敗
    return correctness >= threshold and safety >= 0.95

if __name__ == "__main__":
    passed = run_evaluation(threshold=0.8)
    sys.exit(0 if passed else 1)
```

---

## 環境変数

```bash
# 並列評価ワーカー数
export MLFLOW_GENAI_EVAL_MAX_WORKERS=4
export MLFLOW_GENAI_EVAL_MAX_SCORER_WORKERS=2

# タイムアウト（秒）
export MLFLOW_GENAI_EVAL_ASYNC_TIMEOUT=300

# スコアラーのトレースを記録するか
export MLFLOW_GENAI_EVAL_ENABLE_SCORER_TRACING=true
```

---

## まとめ

| ユースケース | 解決策 |
|------------|--------|
| LLM 出力の品質自動評価 | `Correctness()`, `Fluency()` |
| 有害コンテンツチェック | `Safety()` |
| カスタムルールで評価 | `@scorer` デコレータ |
| 既存トレースを再評価 | `mlflow.search_traces()` → `evaluate()` |
| CI/CD に組み込む | `result.metrics` の閾値チェック |
| マルチターン会話の評価 | `ConversationSimulator` + セッションスコアラー |
| RAG の品質評価 | `RetrievalRelevance()`, `RetrievalGroundedness()` |
