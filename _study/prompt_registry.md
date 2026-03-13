# MLflow Prompt Registry — NestJS 開発者向けガイド

## TL;DR

MLflow Prompt Registry は「LLM プロンプトの npm レジストリ」。
バージョン管理・Alias（production/staging）・テンプレート変数・モデル設定を一元管理し、
A/B テストやロールバックを容易にする。

```
npm install my-prompt@production
      ↕
mlflow.genai.load_prompt("prompts:/my-prompt@production")
```

---

## NestJS / npm との対応表

| npm / Node.js の概念 | MLflow Prompt Registry の対応 |
|---------------------|-------------------------------|
| パッケージ名 | `Prompt.name` |
| バージョン番号 (`1.2.3`) | `PromptVersion.version` (整数: 1, 2, 3...) |
| `npm dist-tag` (latest/stable) | `set_prompt_alias()` (@production/@staging/@latest) |
| `package.json` | `model_config` + `response_format` |
| npm registry | MLflow Tracking Server |
| `npm publish` | `mlflow.genai.register_prompt()` |
| `require('my-pkg')` | `mlflow.genai.load_prompt()` |
| TTL キャッシュ | `PromptCache` (alias: 60秒, version: 無期限) |

**主要な相違点**: npm は SemVer だが MLflow は単純な整数インクリメント。

---

## ディレクトリ構造

```
mlflow/
├── genai/prompts/
│   ├── __init__.py          # メイン API (register_prompt, load_prompt, etc.)
│   └── utils.py             # format_prompt() テンプレート変数置換
├── prompt/
│   ├── constants.py         # タグキー定数定義
│   └── registry_utils.py   # PromptCache, バリデーション
└── entities/model_registry/
    ├── prompt.py            # Prompt エンティティ
    └── prompt_version.py    # PromptVersion エンティティ
```

**重要**: Prompt は内部的に **Model Registry の RegisteredModel + ModelVersion** として実装されている。
`IS_PROMPT_TAG_KEY = "mlflow.prompt.is_prompt": "true"` タグで識別。

---

## クイックスタート

```python
import mlflow

# 1. プロンプトを登録（npm publish 相当）
prompt_v1 = mlflow.genai.register_prompt(
    name="summarizer",
    template="Summarize this text in {{style}}: {{text}}",
    commit_message="Initial version",
)
# PromptVersion(name=summarizer, version=1)

# 2. Alias を設定（npm dist-tag add 相当）
mlflow.genai.set_prompt_alias("summarizer", "production", version=1)

# 3. 読み込み（require() 相当）
prompt = mlflow.genai.load_prompt("prompts:/summarizer@production")

# 4. テンプレート変数を埋めて使用
result = prompt.format(style="bullet points", text="Long article about AI...")
# "Summarize this text in bullet points: Long article about AI..."
```

---

## API リファレンス

### register_prompt

```python
mlflow.genai.register_prompt(
    name: str,
    template: str | list[dict],   # テキストまたはチャット形式
    commit_message: str | None = None,
    tags: dict[str, str] | None = None,
    response_format: type[BaseModel] | dict | None = None,  # 構造化出力スキーマ
    model_config: PromptModelConfig | dict | None = None,   # モデル設定
) -> PromptVersion
```

- 初回呼び出し: 新しい RegisteredModel を作成（v1）
- 同名で再呼び出し: 新しいバージョンを追加（v2, v3, ...）

### load_prompt

```python
mlflow.genai.load_prompt(
    name_or_uri: str,                  # "name", "prompts:/name/1", "prompts:/name@alias"
    version: str | int | None = None,
    allow_missing: bool = False,       # True: プロンプト不在でも None を返す
    cache_ttl_seconds: float | None = None,  # None: 無期限キャッシュ
) -> PromptVersion
```

**URI 形式:**

```python
# 名前のみ（最新版）
mlflow.genai.load_prompt("summarizer")

# バージョン指定
mlflow.genai.load_prompt("prompts:/summarizer/2")
mlflow.genai.load_prompt("summarizer", version=2)

# Alias 指定（推奨: 本番では @production）
mlflow.genai.load_prompt("prompts:/summarizer@production")
mlflow.genai.load_prompt("prompts:/summarizer@latest")   # 最新版
```

### Alias 管理

```python
# Alias 設定（npm dist-tag add 相当）
mlflow.genai.set_prompt_alias(name="summarizer", alias="production", version=1)
mlflow.genai.set_prompt_alias(name="summarizer", alias="staging", version=2)

# Alias 削除
mlflow.genai.delete_prompt_alias(name="summarizer", alias="staging")
```

### プロンプト検索

```python
# 全プロンプト一覧
prompts = mlflow.genai.search_prompts()

# フィルタ付き検索
prompts = mlflow.genai.search_prompts(filter_string="name LIKE 'summarize%'")
for p in prompts:
    print(p.name, p.latest_versions)
```

---

## テンプレート形式

### 1. テキストプロンプト（二重括弧形式）

```python
mlflow.genai.register_prompt(
    name="greeting",
    template="Respond as a {{style}} AI. User says: {{user_message}}"
)

prompt = mlflow.genai.load_prompt("greeting", version=1)
result = prompt.format(style="friendly", user_message="Hello!")
# "Respond as a friendly AI. User says: Hello!"

# 抽出された変数一覧
print(prompt.variables)  # {"style", "user_message"}
```

### 2. チャットプロンプト（メッセージ配列）

```python
mlflow.genai.register_prompt(
    name="qa_assistant",
    template=[
        {"role": "system", "content": "You are a {{style}} assistant."},
        {"role": "user",   "content": "{{question}}"},
    ]
)

prompt = mlflow.genai.load_prompt("qa_assistant", version=1)
messages = prompt.format(style="helpful", question="What is MLflow?")
# [
#   {"role": "system", "content": "You are a helpful assistant."},
#   {"role": "user",   "content": "What is MLflow?"}
# ]

# OpenAI SDK に直接渡せる
import openai
response = openai.OpenAI().chat.completions.create(
    model="gpt-4o",
    messages=messages,
)
```

### 3. Jinja2 テンプレート（条件分岐・ループ）

```python
mlflow.genai.register_prompt(
    name="conditional",
    template="Hello {% if name %}{{ name }}{% else %}Guest{% endif %}!"
)
prompt.format(name="Alice")  # "Hello Alice!"
prompt.format()              # "Hello Guest!"

# ループ
template = "My friends: {% for f in friends %}{{ f }}{% if not loop.last %}, {% endif %}{% endfor %}"
mlflow.genai.register_prompt(name="loop_example", template=template)
prompt.format(friends=["Alice", "Bob", "Charlie"])
# "My friends: Alice, Bob, Charlie"
```

**セキュリティ**: `SandboxedEnvironment` で危険な操作をブロック済み。

### 4. 部分フォーマット

```python
# 変数の一部だけを埋める（残りは後で）
partial = prompt.format(style="friendly", allow_partial=True)
# テンプレートに {{greeting}} がまだ残った状態の PromptVersion を返す
final = partial.format(greeting="Good morning")
```

### 5. LangChain 互換フォーマット

```python
# {{variable}} を {variable} に変換（LangChain は単一括弧を使用）
langchain_format = prompt.to_single_brace_format()
```

---

## モデル設定とレスポンスフォーマット

### モデル設定

```python
from mlflow.genai.prompts import PromptModelConfig

prompt = mlflow.genai.register_prompt(
    name="structured_qa",
    template="Answer: {{question}}",
    model_config=PromptModelConfig(
        model_name="gpt-4o",
        temperature=0.7,
        max_tokens=1000,
        top_p=0.95,
        extra_params={"anthropic_version": "2023-06-01"}
    )
)

# 後から設定を更新
mlflow.genai.set_prompt_model_config(
    name="structured_qa",
    version=1,
    model_config={"model_name": "gpt-4o-mini", "temperature": 0.5}
)
```

### 構造化出力（Response Format）

```python
from pydantic import BaseModel

class Answer(BaseModel):
    text: str
    confidence: float
    sources: list[str]

prompt = mlflow.genai.register_prompt(
    name="structured_qa",
    template="Answer with sources: {{question}}",
    response_format=Answer,  # Pydantic モデルまたは JSON Schema dict
)
```

---

## Alias による環境管理パターン

### production/staging ワークフロー

```python
# === 開発フロー ===

# 1. 新バージョンを登録
v2 = mlflow.genai.register_prompt(
    name="summarizer",
    template="[Improved] Summarize {{text}} as {{style}}.",
    commit_message="Improved prompt quality",
)
# PromptVersion(version=2)

# 2. staging で検証
mlflow.genai.set_prompt_alias("summarizer", "staging", version=2)
staging_prompt = mlflow.genai.load_prompt("prompts:/summarizer@staging")
# ... テスト実行 ...

# 3. 本番に昇格（ロールバックも同じ操作）
mlflow.genai.set_prompt_alias("summarizer", "production", version=2)

# 4. 問題があればロールバック
mlflow.genai.set_prompt_alias("summarizer", "production", version=1)
```

### アプリケーションコードでの使い方

```python
import os
import mlflow

# 環境変数でバージョンを制御
PROMPT_ALIAS = os.getenv("PROMPT_ALIAS", "production")

def summarize(text: str, style: str = "bullet points") -> str:
    # Alias で読み込み（デプロイ時に alias を切り替えるだけで OK）
    prompt = mlflow.genai.load_prompt(
        f"prompts:/summarizer@{PROMPT_ALIAS}",
        cache_ttl_seconds=60,   # 60 秒ごとに最新版を取得
    )
    return prompt.format(text=text, style=style)
```

---

## キャッシング機構

```python
# mlflow/prompt/registry_utils.py
class PromptCache:
    """スレッドセーフなシングルトンキャッシュ"""

    # デフォルト TTL
    # - alias ベース: 60 秒（MLFLOW_ALIAS_PROMPT_CACHE_TTL_SECONDS 環境変数で変更可能）
    # - version ベース: 無期限（常に同じ内容のため）
```

```bash
# TTL を環境変数で設定
export MLFLOW_ALIAS_PROMPT_CACHE_TTL_SECONDS=300   # 5分
export MLFLOW_VERSION_PROMPT_CACHE_TTL_SECONDS=3600  # 1時間
```

```python
# 特定プロンプトのキャッシュをクリア
from mlflow.prompt.registry_utils import PromptCache
cache = PromptCache.get_instance()
cache.delete_all("summarizer")
cache.clear()  # 全キャッシュクリア
```

---

## 内部実装：Model Registry との関係

Prompt は **Model Registry の RegisteredModel + ModelVersion** として保存される。

```
RegisteredModel
  name: "summarizer"
  tags: { "mlflow.prompt.is_prompt": "true" }   ← Prompt 判別タグ

ModelVersion (version=1)
  tags: {
    "mlflow.prompt.text": "Summarize {{text}} as {{style}}.",  ← テンプレート本体
    "_mlflow_prompt_type": "text",           ← "text" or "chat"
    "_mlflow_prompt_response_format": "{...}", ← JSON Schema
    "_mlflow_prompt_model_config": "{...}",    ← モデル設定 JSON
  }
```

```python
# タグキー定数 (mlflow/prompt/constants.py)
IS_PROMPT_TAG_KEY = "mlflow.prompt.is_prompt"
PROMPT_TEXT_TAG_KEY = "mlflow.prompt.text"
PROMPT_TYPE_TAG_KEY = "_mlflow_prompt_type"
RESPONSE_FORMAT_TAG_KEY = "_mlflow_prompt_response_format"
PROMPT_MODEL_CONFIG_TAG_KEY = "_mlflow_prompt_model_config"

# テンプレート変数を抽出する正規表現
PROMPT_TEMPLATE_VARIABLE_PATTERN = re.compile(
    r"\{\{\s*([a-zA-Z_][a-zA-Z0-9_]*(?:\.[a-zA-Z_][a-zA-Z0-9_]*)*)\s*\}\}"
)
# ✅ {{name}}, {{user.first_name}}, {{ spaced }}
# ❌ {{123invalid}} （数字始まり不可）
```

---

## NestJS アプリへの組み込みパターン

Python 側でプロンプトを管理し、NestJS は HTTP 経由で MLflow サーバーからプロンプトを取得する。

### オプション A: Python サービス経由（推奨）

```
NestJS  →  Python FastAPI  →  MLflow Prompt Registry
```

```python
# Python FastAPI サービス
from fastapi import FastAPI
import mlflow

app = FastAPI()

@app.get("/prompts/{name}")
async def get_prompt(name: str, alias: str = "production", **kwargs):
    prompt = mlflow.genai.load_prompt(f"prompts:/{name}@{alias}")
    # テンプレート変数を kwargs で埋める
    formatted = prompt.format(**kwargs)
    return {"content": formatted}
```

```typescript
// NestJS から呼び出し
const response = await fetch(
  `${PROMPT_SERVICE_URL}/prompts/summarizer?alias=production&style=bullet+points&text=${text}`
);
const { content } = await response.json();
```

### オプション B: MLflow REST API 直接呼び出し

```typescript
// MLflow REST API でプロンプトバージョンを取得
const response = await fetch(
  `${MLFLOW_URL}/api/2.0/mlflow/registered-models/get?name=summarizer`
);
// テンプレートを取得して Node.js 側でレンダリング
```

---

## 名前の命名規則

```python
# 有効な名前（正規表現: ^[a-zA-Z0-9_.-]+$）
"summarizer"            # ✅
"my_prompt"             # ✅
"company.team.prompt"   # ✅ ドット区切りで階層を表現できる
"prompt-v2"             # ✅

# 無効な名前
"my prompt"             # ❌ スペース不可
"my/prompt"             # ❌ スラッシュ不可
```

---

## まとめ

| ユースケース | 解決策 |
|------------|--------|
| プロンプトのバージョン管理 | `register_prompt()` で自動インクリメント |
| 本番/ステージング切り替え | `set_prompt_alias()` で Alias を変更するだけ |
| ロールバック | `set_prompt_alias("name", "production", version=1)` |
| A/B テスト | v1 と v2 に異なる Alias を付けて比較 |
| テンプレート変数 | `{{variable}}` 形式、Jinja2 制御構文も使用可 |
| 構造化出力 | `response_format=PydanticModel` でスキーマ定義 |
| チーム共有 | MLflow Tracking Server に全員がアクセス |
