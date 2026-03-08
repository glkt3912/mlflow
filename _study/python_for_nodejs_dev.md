# Python コード読み方ガイド — Node.js/NestJS 開発者向け

> MLflow のソースを読んでいると「この構文は何？」と止まる場面が多い。
> NestJS の知識を起点に、Python の構文・パターンを整理します。

---

## 目次

1. [型ヒント（Type Hints）](#1-型ヒント)
2. [dataclass](#2-dataclass)
3. [デコレーター](#3-デコレーター)
4. [contextmanager / with 文](#4-contextmanager--with-文)
5. [`__init__.py` とモジュール構造](#5-__init__py-とモジュール構造)
6. [抽象クラスと `@abstractmethod`](#6-抽象クラスと-abstractmethod)
7. [`*args` と `**kwargs`](#7-args-と-kwargs)
8. [リスト内包表記・ジェネレーター](#8-リスト内包表記ジェネレーター)
9. [ClassVar・クラス変数とインスタンス変数](#9-classvarクラス変数とインスタンス変数)
10. [例外処理のパターン](#10-例外処理のパターン)
11. [threading と GIL](#11-threading-と-gil)
12. [よく見る MLflow 固有パターン](#12-よく見る-mlflow-固有パターン)

---

## 1. 型ヒント

Python 3.5 以降の機能。TypeScript と似ているが **実行時には無視される**（型チェックは mypy 等が別途行う）。

```python
# Python
def log_metric(run_id: str, key: str, value: float, step: int = 0) -> None:
    ...

# TypeScript で書くなら
function logMetric(runId: string, key: string, value: number, step: number = 0): void {}
```

**Union 型:**

```python
# Python 3.10+
def get_run(run_id: str | None) -> Run | None: ...

# Python 3.9 以前（MLflow のソースはこちらが多い）
from typing import Optional, Union
def get_run(run_id: Optional[str]) -> Optional[Run]: ...
# Optional[X] は Union[X, None] の糖衣構文
```

**ジェネリクス:**

```python
from typing import TypeVar, Generic, list

T = TypeVar("T")

class Store(Generic[T]):
    def get(self, key: str) -> T: ...

# TypeScript なら
class Store<T> {
    get(key: string): T {}
}
```

**`dict` と `list` の型:**

```python
params: dict[str, str]         # {[key: string]: string}
metrics: list[float]           # number[]
tags: dict[str, Any]           # {[key: string]: any}
```

---

## 2. dataclass

TypeScript の `class` + プロパティ定義の糖衣構文。ボイラープレートを減らすデコレーター。

```python
from dataclasses import dataclass, field

@dataclass
class RunInfo:
    run_id: str
    experiment_id: str
    status: str = "RUNNING"          # デフォルト値
    tags: dict = field(default_factory=dict)  # ミュータブルなデフォルト値

# 自動生成されるもの:
# - __init__(self, run_id, experiment_id, status="RUNNING", tags=None)
# - __repr__
# - __eq__
```

```typescript
// TypeScript で同等なもの
class RunInfo {
  constructor(
    public runId: string,
    public experimentId: string,
    public status: string = "RUNNING",
    public tags: Record<string, string> = {},
  ) {}
}
```

**`field(default_factory=dict)` が必要な理由:**

Python のデフォルト引数はクラス定義時に一度だけ評価される。
`tags: dict = {}` と書くと全インスタンスが同じ辞書を共有してしまう（有名なバグ）。

```python
# NG（全インスタンスが同じ list を参照する）
@dataclass
class Bad:
    items: list = []  # TypeError: mutable default is not allowed

# OK
@dataclass
class Good:
    items: list = field(default_factory=list)
```

---

## 3. デコレーター

NestJS の `@Controller()`, `@Injectable()` と同じ発想。関数やクラスをラップする。

### 関数デコレーター

```python
# 定義
def log_calls(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Done {func.__name__}")
        return result
    return wrapper

# 使用
@log_calls
def train(lr: float) -> None:
    ...

# ↑ は以下と同じ
train = log_calls(train)
```

```typescript
// TypeScript の Method Decorator と同じ発想
function LogCalls(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${key}`);
    return original.apply(this, args);
  };
}
```

### パラメーターを取るデコレーター（MLflow で多用）

```python
# 定義（ファクトリー関数パターン）
def autologging_integration(name: str):
    def decorator(func):
        def wrapper(*args, **kwargs):
            AUTOLOGGING_INTEGRATIONS[name] = {...}  # 設定を保存
            return func(*args, **kwargs)
        return wrapper
    return decorator

# 使用
@autologging_integration("sklearn")
def autolog(log_models=True, ...):
    ...

# ↑ は以下と同じ
autolog = autologging_integration("sklearn")(autolog)
```

### クラスデコレーター

```python
@developer_stable   # ← 公開 API として安定していることを宣言するマーカー
class MlflowClient:
    ...
```

---

## 4. contextmanager / with 文

NestJS にはない概念。「必ず後処理を実行する」ためのパターン。

### 基本: with 文

```python
# ファイル操作（代表例）
with open("file.txt", "r") as f:
    content = f.read()
# ← ここで自動的に f.close() される（例外が出ても）
```

TypeScript で言えば `try/finally` を自動化したもの：

```typescript
// TypeScript
const f = fs.openSync("file.txt", "r");
try {
  const content = fs.readFileSync(f, "utf-8");
} finally {
  fs.closeSync(f); // 必ず実行
}
```

### `@contextmanager` — 関数で with ブロックを定義

```python
from contextlib import contextmanager

@contextmanager
def managed_session():
    session = Session()
    try:
        yield session    # ← ここで with ブロックの中に入る
        session.commit()
    except Exception:
        session.rollback()
        raise
    finally:
        session.close()

# 使用
with managed_session() as session:
    session.add(run)    # ← yield の戻り値が session に入る
```

### MLflow での使用例

```python
# mlflow.start_run() は contextmanager
with mlflow.start_run() as run:
    mlflow.log_param("lr", 0.01)
    # ← ブロックを抜けると自動的に Run が終了される
```

`__enter__` / `__exit__` を持つクラスも同じ。

```python
class ManagedSessionMaker:
    def __enter__(self):
        self.session = Session()
        return self.session

    def __exit__(self, exc_type, exc_val, exc_tb):
        if exc_type:
            self.session.rollback()
        else:
            self.session.commit()
        self.session.close()
```

---

## 5. `__init__.py` とモジュール構造

Node.js の `index.ts` に相当。ディレクトリをパッケージとして扱い、公開 API を定義する。

```
mlflow/
├── __init__.py          ← import mlflow したときに読まれる（= index.ts）
├── tracking/
│   ├── __init__.py      ← import mlflow.tracking したときに読まれる
│   └── fluent.py
└── utils/
    └── __init__.py
```

```python
# mlflow/__init__.py
from mlflow.tracking.fluent import (
    start_run,
    log_metric,
    log_param,
    ...
)

# これにより:
import mlflow
mlflow.start_run()  # ← mlflow.tracking.fluent.start_run() が呼ばれる
```

```typescript
// TypeScript の barrel export と同じ
// src/index.ts
export { startRun, logMetric } from "./tracking/fluent";
```

### `from X import Y` vs `import X`

```python
# 特定のものだけ取り込む（NestJS の名前付き import）
from mlflow.tracking import MlflowClient

# モジュール全体を取り込む（namespace import）
import mlflow.tracking as tracking

# TypeScript なら
import { MlflowClient } from "./tracking";
import * as tracking from "./tracking";
```

---

## 6. 抽象クラスと `@abstractmethod`

NestJS の `interface` + `implements` に相当。

```python
from abc import ABC, abstractmethod

class AbstractStore(ABC):  # ABC = Abstract Base Class
    @abstractmethod
    def log_metric(self, run_id: str, metric: Metric) -> None:
        """サブクラスで必ず実装する"""
        ...

    def log_metrics(self, run_id: str, metrics: list[Metric]) -> None:
        """デフォルト実装あり（override 可能）"""
        for metric in metrics:
            self.log_metric(run_id, metric)

class SqlAlchemyStore(AbstractStore):
    def log_metric(self, run_id: str, metric: Metric) -> None:
        # 実際の DB 操作
        ...
```

```typescript
// TypeScript なら
interface AbstractStore {
  logMetric(runId: string, metric: Metric): void;
}

class SqlAlchemyStore implements AbstractStore {
  logMetric(runId: string, metric: Metric): void {
    // DB 操作
  }
}
```

**`@abstractmethod` を実装しないとどうなる？**

```python
class BadStore(AbstractStore):
    pass  # log_metric を実装しない

store = BadStore()
# → TypeError: Can't instantiate abstract class BadStore
#   with abstract method log_metric
```

---

## 7. `*args` と `**kwargs`

可変長引数。JavaScript の `...args` と Rest Parameters に対応。

```python
# *args → 位置引数をタプルで受ける
def func(*args):
    print(args)  # (1, 2, 3)

func(1, 2, 3)

# **kwargs → キーワード引数を辞書で受ける
def func(**kwargs):
    print(kwargs)  # {"a": 1, "b": 2}

func(a=1, b=2)
```

```typescript
// TypeScript の対応
function func(...args: any[]) {
  console.log(args); // [1, 2, 3]
}

function func(options: Record<string, any>) {
  console.log(options); // {a: 1, b: 2}
}
```

**MLflow での典型的な使い方:**

```python
# safe_patch_function で元の関数に引数をそのまま渡す
def safe_patch_function(*args, **kwargs):
    # 前処理
    result = original_function(*args, **kwargs)  # スプレッドして渡す
    # 後処理
    return result
```

```typescript
// TypeScript なら
function safePatchFunction(...args: any[]) {
  const result = originalFunction(...args);
  return result;
}
```

---

## 8. リスト内包表記・ジェネレーター

短く書くための Python 固有の構文。最初は読みにくいが慣れると速い。

### リスト内包表記

```python
# 通常の for ループ
result = []
for x in range(10):
    if x % 2 == 0:
        result.append(x * 2)

# リスト内包表記（同じ意味）
result = [x * 2 for x in range(10) if x % 2 == 0]
# → [0, 4, 8, 12, 16]
```

```typescript
// TypeScript なら
const result = Array.from({ length: 10 }, (_, x) => x)
  .filter((x) => x % 2 === 0)
  .map((x) => x * 2);
```

**MLflow の実際のコード例:**

```python
# _project_spec.py
entry_points = {
    name: EntryPoint(name, ep.get("parameters", {}), ep.get("command"))
    for name, ep in yaml_obj.get("entry_points", {}).items()
}
# ↑ 辞書内包表記（リスト内包表記の辞書版）
```

```typescript
// TypeScript なら
const entryPoints = Object.fromEntries(
  Object.entries(yamlObj.entry_points ?? {}).map(([name, ep]) => [
    name,
    new EntryPoint(name, ep.parameters ?? {}, ep.command),
  ]),
);
```

### ジェネレーター（`yield`）

```python
def gen_numbers():
    for i in range(5):
        yield i  # ← 呼ばれるたびに1つずつ返す

for n in gen_numbers():
    print(n)  # 0, 1, 2, 3, 4
```

```typescript
// TypeScript の Generator
function* genNumbers() {
  for (let i = 0; i < 5; i++) {
    yield i;
  }
}
```

---

## 9. ClassVar・クラス変数とインスタンス変数

NestJS の `static` プロパティに相当。

```python
class _AutologgingSessionManager:
    _session = None  # ← クラス変数（全インスタンスで共有）

    def __init__(self):
        self.name = "instance"  # ← インスタンス変数（各インスタンス固有）

    @classmethod
    def active_session(cls):  # cls = クラス自身（TypeScript の this ではなく typeof this）
        return cls._session

    @staticmethod
    def reset():  # self も cls も不要
        _AutologgingSessionManager._session = None
```

```typescript
class AutologgingSessionManager {
  private static _session: Session | null = null; // static = クラス変数

  static activeSession() {
    return AutologgingSessionManager._session;
  }

  static reset() {
    AutologgingSessionManager._session = null;
  }
}
```

---

## 10. 例外処理のパターン

```python
# 基本
try:
    result = risky_operation()
except ValueError as e:      # 特定の例外型をキャッチ
    print(f"ValueError: {e}")
except (TypeError, KeyError): # 複数の型をまとめてキャッチ
    pass
except Exception as e:        # 全例外キャッチ
    raise RuntimeError("Wrapped") from e  # 例外の連鎖（cause を保持）
else:
    print("成功")              # 例外が出なかった場合
finally:
    cleanup()                  # 必ず実行
```

```typescript
// TypeScript
try {
  const result = riskyOperation();
  console.log("成功");
} catch (e) {
  if (e instanceof ValueError) {
    console.log(`ValueError: ${e}`);
  }
  throw new Error(`Wrapped: ${e}`);
} finally {
  cleanup();
}
```

**MLflow で頻出する `IntegrityError` のリトライ:**

```python
from sqlalchemy.exc import IntegrityError

for attempt in range(max_retries):
    try:
        session.add(record)
        session.commit()
        break  # 成功したらループを抜ける
    except IntegrityError:
        session.rollback()
        if attempt == max_retries - 1:
            raise  # 最後の試行で失敗したら再 raise
        time.sleep(backoff * (2 ** attempt))  # 指数バックオフ
```

---

## 11. threading と GIL

Python には **GIL（Global Interpreter Lock）** があり、
CPU バウンドな処理はマルチスレッドで並列化できません。
ただし **I/O バウンドな処理（HTTP・DB・ファイル）は並列化できます**。

MLflow の非同期ログはこの特性を利用しています：

```python
# ThreadPoolExecutor で I/O（HTTP ログ送信）を並列化
from concurrent.futures import ThreadPoolExecutor

executor = ThreadPoolExecutor(max_workers=4)

# log_batch は HTTP I/O → GIL を解放するので並列に動く
future = executor.submit(mlflow_client.log_batch, run_id, metrics=metrics)
future.result()  # 完了待機
```

```typescript
// TypeScript で言えば async/await で HTTP を並列化するのと同じ
const future = fetch("/api/log_batch", { body: JSON.stringify(metrics) });
await future;
```

Node.js と違い Python のデフォルト実行は **シングルスレッド・同期** です。
非同期が必要なら `asyncio` か `ThreadPoolExecutor` を明示的に使います。

---

## 12. よく見る MLflow 固有パターン

### Registry パターン（dict でファクトリーを管理）

```python
# 文字列 → クラスのマッピング
_artifact_repos: dict[str, type] = {}

def register_artifact_repository(scheme: str, repo_class: type):
    _artifact_repos[scheme] = repo_class

def get_artifact_repository(uri: str) -> ArtifactRepository:
    scheme = urllib.parse.urlparse(uri).scheme
    repo_class = _artifact_repos.get(scheme)
    return repo_class(uri)

# 登録
register_artifact_repository("s3", S3ArtifactRepository)
register_artifact_repository("gs", GCSArtifactRepository)

# 使用（NestJS の ModuleRef.get() に近い）
repo = get_artifact_repository("s3://my-bucket/path")
```

### `property` デコレーター（getter）

```python
class Run:
    def __init__(self, info, data):
        self._info = info
        self._data = data

    @property
    def run_id(self) -> str:       # getter（引数なし）
        return self._info.run_id

    @run_id.setter
    def run_id(self, value: str):  # setter
        self._info.run_id = value
```

```typescript
class Run {
  get runId(): string {
    return this._info.runId;
  }
  set runId(value: string) {
    this._info.runId = value;
  }
}
```

### `__all__` — 公開 API の明示

```python
# mlflow/__init__.py
__all__ = ["start_run", "log_metric", "log_param", "MlflowClient"]
# → from mlflow import * したときにこれだけが取り込まれる
```

```typescript
// TypeScript の export 制御と同じ概念
export { startRun, logMetric } from "./tracking";
// 他は外に出ない
```

### `_` プレフィックス — 「内部実装」の慣例

```python
def _run(uri, ...):     # _ 始まり = 内部関数（使わないで）
    ...

def run(uri, ...):      # 公開 API
    return _run(uri, ...)
```

TypeScript の `private` キーワードに近いですが、
Python は言語レベルで強制しません（慣例のみ）。

### 型ガード (`isinstance`)

```python
if isinstance(store, SqlAlchemyStore):
    store.log_batch(...)  # SqlAlchemyStore 固有のメソッドを呼べる

# TypeScript なら
if (store instanceof SqlAlchemyStore) {
    store.logBatch(...);
}
```

### `None` と `is None`

```python
# Python では None の比較に == ではなく is を使う（慣例）
if value is None:
    ...
if value is not None:
    ...

# TypeScript なら
if (value === null || value === undefined) {}
if (value != null) {}
```

---

## まとめ対応表

| Python                     | TypeScript / Node.js                 |
| -------------------------- | ------------------------------------ |
| 型ヒント `x: str`          | 型アノテーション `x: string`         |
| `Optional[X]`              | `X \| null \| undefined`             |
| `@dataclass`               | `class` + コンストラクター           |
| `@abstractmethod`          | `abstract` メソッド / `interface`    |
| `with` 文                  | `try/finally` の自動化               |
| `@contextmanager`          | カスタム `using` / `AsyncDisposable` |
| `*args`                    | `...args: any[]`                     |
| `**kwargs`                 | `options: Record<string, any>`       |
| `[x for x in list]`        | `.map()` / `.filter()`               |
| `{k: v for k, v in items}` | `Object.fromEntries(...)`            |
| `@classmethod` / `cls`     | `static` メソッド                    |
| `@staticmethod`            | `static` メソッド（this 不要版）     |
| `@property`                | `get` / `set` アクセサー             |
| `__init__.py`              | `index.ts` (barrel export)           |
| `__all__`                  | `export { ... }`                     |
| `_prefix`                  | `private` の慣例                     |
| `isinstance(x, T)`         | `x instanceof T`                     |
| `None`                     | `null` / `undefined`                 |
| `is None`                  | `=== null`                           |
| `raise X from Y`           | `throw new X(cause: Y)`              |
| `ThreadPoolExecutor`       | `Promise.all()` / Worker threads     |
