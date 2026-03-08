# MLflow Autologging

## 概要

MLflow Autologging は、機械学習フレームワークの主要 API（`fit()`、`predict()` 等）を動的パッチで差し替え、モデルパラメーター・メトリクス・アーティファクトを自動記録する仕組みです。
ユーザーコードを変更せずに実験追跡を実現します。

---

## アーキテクチャ全体図

```
mlflow.autolog()
      │
      ▼ post-import hook 登録
import sklearn / xgboost / ...
      │
      ▼ setup_autologging() コールバック
mlflow.sklearn.autolog()
      │
      ▼ @autologging_integration デコレーター
AUTOLOGGING_INTEGRATIONS["sklearn"] = {config}
      │
      ▼ safe_patch() × (fit / predict / score)
gorilla でメソッドを動的差し替え
      │
      ▼ ユーザーが model.fit(X, y) を呼ぶ
patched_fit()
      │ ┌────────────────────────────┐
      │ │ _SklearnTrainingSession    │ ← ネスト検知
      │ │   should_log() → True     │
      │ └────────────────────────────┘
      ▼
fit_mlflow(original, self, X, y)
      │
      ├─ _log_pretraining_metadata()  ← params を非同期キュー
      ├─ original.fit(X, y)           ← 本来の学習
      ├─ _log_posttraining_metadata() ← metrics / model / dataset
      └─ autologging_client.flush()   ← log_batch 一括送信
```

---

## エントリーポイント

### `mlflow.autolog()` — グローバル設定

**`mlflow/tracking/fluent.py:3312`**

```python
@autologging_integration("mlflow")
def autolog(
    log_input_examples: bool = False,
    log_model_signatures: bool = True,
    log_models: bool = True,
    log_datasets: bool = True,
    log_traces: bool = True,
    disable: bool = False,
    exclusive: bool = False,
    disable_for_unsupported_versions: bool = False,
    silent: bool = False,
    extra_tags: dict[str, str] | None = None,
    exclude_flavors: list[str] | None = None,
) -> None:
```

内部では `LIBRARY_TO_AUTOLOG_MODULE`（sklearn/xgboost 等）と `GENAI_LIBRARY_TO_AUTOLOG_MODULE`（openai/anthropic 等）の 2 つの辞書を持ち、それぞれに対して `register_post_import_hook()` を呼んで post-import hook を登録します。

```
library まだ未 import → hook に登録 → import 時にコールバック
library すでに import 済み → 即座に autolog を有効化
```

### フレームワーク別 autolog

`mlflow.sklearn.autolog()`, `mlflow.xgboost.autolog()` など各フレームワークが `@autologging_integration(FLAVOR_NAME)` デコレーターを持ちます。

---

## コアインフラ

### `@autologging_integration()` デコレーター

**`mlflow/utils/autologging_utils/__init__.py:387`**

autolog 関数をラップし、以下を担当します：

| 処理               | 説明                                                               |
| ------------------ | ------------------------------------------------------------------ |
| 設定の保存         | `AUTOLOGGING_INTEGRATIONS[name] = {config}`                        |
| スレッド安全       | `autologging_conf_lock`（RLock）で設定変更を保護                   |
| バリデーション     | `disable=False`, `silent=False` がデフォルトであることを確認       |
| 既存パッチ差し戻し | 再呼び出し時に古いパッチを `revert_patches()` で戻す               |
| バージョンチェック | `disable_for_unsupported_versions=True` 時に非対応バージョンを除外 |
| イベントロギング   | autolog 呼び出しを `AutologgingEventLogger` に通知                 |

**グローバル状態辞書（`__init__.py:53-66`）:**

```python
_AUTOLOGGING_GLOBALLY_DISABLED = False     # グローバル無効化フラグ
AUTOLOGGING_CONF_KEY_IS_GLOBALLY_CONFIGURED = "__is_globally_configured"
AUTOLOGGING_INTEGRATIONS: dict[str, dict] = {}  # フレーバー名 → 設定辞書
_autolog_conf_global_lock = RLock()
```

### `AutoLoggingConfig` — 設定データクラス

**`mlflow/utils/autologging_utils/config.py`**

```python
@dataclass
class AutoLoggingConfig:
    log_input_examples: bool
    log_model_signatures: bool
    log_traces: bool
    extra_tags: dict[str, Any] | None = None
    log_models: bool = True

    @classmethod
    def init(cls, flavor_name: str):
        # AUTOLOGGING_INTEGRATIONS から取得
```

フレーバー固有の設定がグローバル設定より優先されます。

---

## パッチ機構

### `safe_patch()` — 安全なメソッド差し替え

**`mlflow/utils/autologging_utils/safety.py:231`**

```python
def safe_patch(
    autologging_integration,  # フレーバー名
    destination,              # パッチ対象クラス（例: LinearRegression）
    function_name,            # メソッド名（例: "fit"）
    patch_function,           # 新しい実装
    manage_run=False,         # Run の自動管理
    extra_tags=None,
)
```

**内部の `safe_patch_function()` 実行フロー（`safety.py:319`）:**

```
safe_patch_function(*args, **kwargs)
  │
  ├─ 1. 警告の制御（reroute/disable）
  ├─ 2. disable / exclusive フラグチェック
  │     disabled → original を直接呼び出して終了
  ├─ 3. _AutologgingSessionManager.start_session()
  ├─ 4. AutologgingEventLogger.log_patch_function_start()
  ├─ 5. patch_function(original, *args, **kwargs)
  │     ├─ 正常完了 → log_patch_function_success()
  │     └─ 例外発生
  │         ├─ original 側の例外 → ユーザーに再 raise
  │         └─ patch 側の例外 → 警告のみ（ユーザーコードを壊さない）
  └─ 6. gorilla でパッチを適用/差し戻し
```

**重要な設計原則: patch 側のバグはユーザーコードを止めない**

```python
# safety.py 内のロジック（概念）
try:
    patch_function(original, *args, **kwargs)
except Exception as e:
    if failed_during_original:
        raise  # ユーザーコードの例外は再 raise
    else:
        log_warning(e)  # autologging のバグは警告だけ
```

### gorilla による動的パッチ

```python
# gorilla でメソッドを差し替え
patch = gorilla.Patch(destination_class, method_name, new_function)
gorilla.apply(patch)

# 差し戻し
gorilla.revert(patch)

# 元のメソッド取得
original = gorilla.get_original_attribute(obj, method_name)
```

### `with_managed_run()` — Run の自動管理

**`safety.py:134`**

`manage_run=True` 時に使用。アクティブな Run がなければ自動作成し、例外時は `FAILED`、正常終了時は `FINISHED` にステータスをセットします。

---

## sklearn autolog の詳細実装

### パッチ対象の生成

**`mlflow/sklearn/__init__.py:2005`**

```python
estimators_to_patch = _gen_estimators_to_patch()
# → sklearn の全推定器（前処理クラス等を除く）
```

### パッチするメソッド

| カテゴリ        | メソッド                                                     | 目的                                       |
| --------------- | ------------------------------------------------------------ | ------------------------------------------ |
| 学習            | `fit`, `fit_transform`, `fit_predict`                        | パラメーター・メトリクス・モデル記録       |
| 推論            | `predict`, `predict_proba`, `transform`, `predict_log_proba` | 予測結果を後続のメトリクス計算に登録       |
| スコア          | `score`                                                      | スコアを PostTraining メトリクスとして記録 |
| sklearn.metrics | 全メトリクス関数                                             | 呼び出し後にメトリクスを自動ログ           |

### `fit_mlflow()` — 学習フロー

**`mlflow/sklearn/__init__.py:1559`**

```python
def fit_mlflow(original, self, *args, **kwargs):
    (X, y_true, sample_weight) = _get_X_y_and_sample_weight(...)

    autologging_client = MlflowAutologgingQueueingClient()

    # 1. 学習前: パラメーターを非同期でキュー
    _log_pretraining_metadata(autologging_client, self, X, y_true)
    params_logging_future = autologging_client.flush(synchronous=False)

    # 2. 本来の学習を実行
    fit_output = original(self, *args, **kwargs)

    # 3. 学習後: メトリクス・モデル・データセットを記録
    _log_posttraining_metadata(autologging_client, self, X, y_true, sample_weight)
    autologging_client.flush(synchronous=True)
    params_logging_future.await_completion()

    return fit_output
```

### 学習前後に記録されるデータ

**学習前 `_log_pretraining_metadata()`（`sklearn/__init__.py:1578`）:**

- `estimator.get_params(deep=True)` → パラメーター
- データセット情報（`log_datasets=True` 時）

**学習後 `_log_posttraining_metadata()`（`sklearn/__init__.py:1624`）:**

| 項目                         | 条件                               |
| ---------------------------- | ---------------------------------- |
| 入力例（input_example）      | `log_input_examples=True`          |
| モデルシグネチャ             | `log_model_signatures=True`        |
| 学習済みモデル               | `log_models=True`                  |
| トレーニングメトリクス       | 常に（accuracy/r2/mse 等）         |
| データセット情報             | `log_datasets=True`                |
| ハイパーパラメーター探索結果 | GridSearchCV/RandomizedSearchCV 時 |

### `_SklearnTrainingSession` — ネスト検知

**`mlflow/utils/autologging_utils/__init__.py:592`**

```python
class _TrainingSession:
    _session_stack = []  # スタックでネスト管理

    def should_log(self) -> bool:
        # ルートセッション → True
        # 子セッション かつ allow_children=True かつ 異なる推定器 → True
        # それ以外（ネストした同一推定器）→ False
```

**用途:** GridSearchCV 等のメタ推定器が内部で複数回 `fit()` を呼ぶ際、子推定器のログを抑制してルート推定器のログのみ記録します。

---

## MlflowAutologgingQueueingClient — バッチロギング

**`mlflow/utils/autologging_utils/client.py:100`**

```python
class MlflowAutologgingQueueingClient:
    _pending_ops_by_run_id: dict[str, _PendingRunOperations]
```

### 設計思想

`log_metric()` を 1 回ずつ呼ぶと HTTP リクエストが都度発生する。
QueueingClient はすべての操作をメモリにキューイングし、`flush()` 時に `log_batch()` で一括送信します。

### キュー操作

```python
client.log_metrics(run_id, metrics, step)  # メモリに追加
client.log_params(run_id, params)           # メモリに追加
client.set_tags(run_id, tags)               # メモリに追加

# 一括送信
future = client.flush(synchronous=False)   # 非同期（params 用）
client.flush(synchronous=True)             # 同期（メトリクス完了待ち）
future.await_completion()
```

`flush()` は `_AUTOLOGGING_QUEUEING_CLIENT_THREAD_POOL`（ThreadPoolExecutor）にタスクを投入し、`RunOperations` オブジェクトで完了を追跡します。

---

## セッション管理

### `_AutologgingSessionManager`

**`mlflow/utils/autologging_utils/safety.py:737`**

```python
class AutologgingSession:
    integration: str
    id: str
    state: str  # "running" | "succeeded" | "failed"

class _AutologgingSessionManager:
    _session = None  # クラス変数で現在のセッションを保持

    @classmethod
    @contextmanager
    def start_session(cls, integration):
        # ネスト時は既存セッションを再利用（新規作成しない）
        yield session
```

**役割:**

- 同一スレッド内の autologging ネストを検知
- `exclusive=True` 時にユーザーが手動作成した Run を保護
- デバッグ用にセッション状態を追跡

---

## イベントロギングシステム

**`mlflow/utils/autologging_utils/events.py:19`**

```python
class AutologgingEventLoggerWrapper:
    # autolog 関数の呼び出し
    def log_autolog_called(self, integration, call_args, call_kwargs)
    def log_autolog_succeeded(self, ...)
    def log_autolog_reverted(self, ...)

    # パッチ関数のライフサイクル
    def log_patch_function_start(self, session, patch_obj, args, kwargs)
    def log_patch_function_success(self, ...)
    def log_patch_function_error(self, ..., exception)

    # 元の関数のライフサイクル
    def log_original_function_start(self, ...)
    def log_original_function_success(self, ...)
    def log_original_function_error(self, ..., exception)
```

デバッグ・モニタリング用。デフォルト実装は `logging.debug()` に出力します。

---

## 警告制御

**`mlflow/utils/autologging_utils/logging_and_warnings.py`**

autologging 実行中に不要な警告が出ないよう 2 種のコンテキストマネージャーを提供します。

| コンテキストマネージャー                    | 対象                    |
| ------------------------------------------- | ----------------------- |
| `MlflowEventsAndWarningsBehaviorGlobally`   | MLflow 自身の警告・ログ |
| `NonMlflowWarningsBehaviorForCurrentThread` | フレームワーク側の警告  |

`safe_patch_function()` 内で自動適用されます（`safety.py:348-370`）。

---

## バージョン検証

**`mlflow/utils/autologging_utils/versioning.py:46`**

```python
def is_flavor_supported_for_associated_package_versions(flavor_name) -> bool:
    # mlflow/ml-package-versions.yml を参照
    # インストール済みパッケージのバージョンがサポート範囲内か確認
```

`disable_for_unsupported_versions=True` 時に呼ばれます。サポート外バージョンでは autolog を自動無効化します。

---

## 学習後メトリクス自動ログ（PostTraining Metrics）

### `patched_metric_api()` — sklearn.metrics の自動記録

**`sklearn/__init__.py:1887`**

```python
def patched_metric_api(original, *args, **kwargs):
    if _AUTOLOGGING_METRICS_MANAGER.should_log_post_training_metrics():
        run_id = _AUTOLOGGING_METRICS_MANAGER.get_run_id_for_model(...)
        result = original(*args, **kwargs)
        _AUTOLOGGING_METRICS_MANAGER.log_post_training_metric(run_id, metric_name, result)
        return result
```

**メトリクス名の形式:**

```
accuracy_score[-{call_index}]_{dataset_name}
# 例: accuracy_score[0]_x_train
```

### `_AutologgingMetricsManager` — 状態追跡

- モデルオブジェクト → run_id のマッピング
- 予測結果 → データセット名のマッピング
- ネストされたメトリクス API 呼び出しの管理

---

## 完全なデータフロー（sklearn.fit() の例）

```
mlflow.autolog()
  └→ register_post_import_hook("sklearn", setup_autologging)

import sklearn
  └→ setup_autologging() が発火
     └→ mlflow.sklearn.autolog(**params)
        └→ @autologging_integration("sklearn")
           └→ AUTOLOGGING_INTEGRATIONS["sklearn"] = {config}
           └→ safe_patch(LinearRegression, "fit", patched_fit)
              └→ gorilla.apply(patch)

model.fit(X_train, y_train)
  └→ patched_fit(original, model, X_train, y_train)
     └→ with _SklearnTrainingSession(estimator=model):
        └→ should_log() → True
           └→ fit_mlflow(original, model, X_train, y_train)
              ├─ MlflowAutologgingQueueingClient()
              ├─ log_params({"alpha": 1.0, ...})   [非同期]
              ├─ flush(synchronous=False)            [params 非同期送信]
              ├─ original(model, X_train, y_train)  [本来の学習]
              ├─ _log_posttraining_metadata()
              │   ├─ input_example の取得
              │   ├─ model signature の推論
              │   ├─ mlflow.sklearn.log_model()
              │   └─ _log_estimator_content()
              │       ├─ model.score(X_train, y_train) → train_score
              │       └─ log_metrics({"training_r2_score": 0.95})
              └─ flush(synchronous=True)             [メトリクス同期送信]
                  └→ MlflowClient.log_batch()
                     └→ TrackingServiceClient.log_batch()
                        └→ SqlAlchemyStore._log_metrics()

model.predict(X_test)
  └→ patched_predict() → 予測結果をメトリクスマネージャーに登録

accuracy_score(y_test, y_pred)
  └→ patched_metric_api()
     ├─ run_id = metrics_manager.get_run_id(model)
     ├─ original(y_test, y_pred) → 0.92
     └─ log_metric("accuracy_score[0]_x_test", 0.92)
```

---

## 設定の優先順位

```
フレームワーク固有の autolog() パラメーター
        ↓ 上書き
mlflow.autolog() のグローバル設定
        ↓ フォールバック
デフォルト値（各パラメーターの default）
```

---

## 主要な設定キー

| キー                               | デフォルト | 説明                         |
| ---------------------------------- | ---------- | ---------------------------- |
| `disable`                          | `False`    | autolog の無効化             |
| `silent`                           | `False`    | 警告・イベントログを抑制     |
| `exclusive`                        | `False`    | ユーザー作成 Run を除外      |
| `disable_for_unsupported_versions` | `False`    | 非対応バージョンで無効化     |
| `log_models`                       | `True`     | 学習済みモデルを記録         |
| `log_input_examples`               | `False`    | 入力例を記録                 |
| `log_model_signatures`             | `True`     | モデルシグネチャを推論・記録 |
| `log_datasets`                     | `True`     | データセット情報を記録       |
| `extra_tags`                       | `None`     | 追加タグ                     |

---

## ディレクトリ構造

```
mlflow/utils/autologging_utils/
├── __init__.py          # @autologging_integration, AUTOLOGGING_INTEGRATIONS
├── safety.py            # safe_patch(), with_managed_run(), _AutologgingSessionManager
├── client.py            # MlflowAutologgingQueueingClient
├── config.py            # AutoLoggingConfig
├── versioning.py        # バージョン検証
├── events.py            # AutologgingEventLoggerWrapper
└── logging_and_warnings.py  # 警告制御コンテキストマネージャー

mlflow/sklearn/__init__.py   # sklearn: fit/predict/score パッチ + fit_mlflow()
mlflow/sklearn/utils.py      # _log_estimator_content() 等ヘルパー
mlflow/xgboost/_autolog.py   # XGBoost: callback ベース
mlflow/keras/autologging.py  # Keras: Callback クラスを注入
mlflow/tensorflow/autologging.py
mlflow/tracking/fluent.py    # mlflow.autolog() 本体（:3312）
```

---

## 関連ドキュメント

- [architecture.md](architecture.md) — Fluent API レイヤー全体像
- [tracking.md](tracking.md) — log_batch() から Store までのフロー
- [store_sqlalchemy.md](store_sqlalchemy.md) — log_batch() の DB 書き込み実装
