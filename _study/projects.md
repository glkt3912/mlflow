# MLflow Projects

## 概要

MLflow Projects は、機械学習コードを **再現可能な形式でパッケージ化・実行** する仕組みです。
`MLproject` ファイルで環境・エントリーポイント・パラメーターを宣言し、`mlflow.run()` でローカル・Databricks・Kubernetes 等の任意のバックエンドで実行できます。

---

## アーキテクチャ全体図

```
mlflow.run(uri, parameters, backend="local")
           │
           ▼ __init__.py
    _resolve_experiment_id()
           │
           ▼ _run()
    ┌──────────────────────────────┐
    │  backend="local"             │
    │  LocalBackend().run()        │
    └──────────────────────────────┘
           │
    ┌──────┴────────────────────────────────────────┐
    │ 1. fetch_and_validate_project()               │
    │ 2. load_project() ← MLproject YAML 解析       │
    │ 3. get_or_create_run() ← MLflow Run 作成      │
    │ 4. 環境セットアップ（Conda/venv/Docker）       │
    │ 5. EntryPoint.compute_command()               │
    │ 6. subprocess.Popen(command)                  │
    └───────────────────────────────────────────────┘
           │
           ▼
    LocalSubmittedRun(run_id, process)
```

---

## ディレクトリ構造

```
mlflow/projects/
├── __init__.py          # mlflow.run() / _run() エントリーポイント（447行）
├── _project_spec.py     # MLproject YAML 解析・Project/EntryPoint クラス（360行）
├── utils.py             # プロジェクト取得・Run 作成・env var 設定（340行）
├── submitted_run.py     # SubmittedRun 抽象クラス・LocalSubmittedRun（106行）
├── env_type.py          # 環境タイプ定数（DOCKER/PYTHON/CONDA）
├── docker.py            # Docker イメージ構築・実行コマンド生成（167行）
├── databricks.py        # Databricks Jobs API 統合（611行）
├── kubernetes.py        # Kubernetes Job 統合（165行）
└── backend/
    ├── abstract_backend.py  # AbstractBackend 抽象クラス
    ├── loader.py            # バックエンド動的ロード
    └── local.py             # LocalBackend（429行）
```

---

## MLproject ファイル

### YAML 構造例

```yaml
name: my_project

# 環境定義（3種から1つのみ選択）
conda_env: conda.yaml # Conda 環境
# python_env: python_env.yaml  # Virtualenv 環境
# docker_env:                  # Docker 環境
#   image: my-image:latest

entry_points:
  main:
    parameters:
      alpha:
        type: float
        default: 0.5
      data:
        type: path # リモート URI は自動ダウンロード
        default: "data/train.csv"
    command: "python train.py --alpha {alpha} --data {data}"

  validate:
    parameters:
      model_uri: { type: uri }
    command: "python validate.py {model_uri}"
```

### パラメータ型

| 型              | 説明                                                       |
| --------------- | ---------------------------------------------------------- |
| `string`        | そのまま渡す（デフォルト）                                 |
| `float` / `int` | 数値（検証のみ、文字列として渡す）                         |
| `path`          | ローカルパス → 絶対パス化、リモート URI → 自動ダウンロード |
| `uri`           | URI 検証のみ。ダウンロードはしない                         |

### 環境タイプ

| 型               | キー          | 環境マネージャー                            |
| ---------------- | ------------- | ------------------------------------------- |
| Conda            | `conda_env:`  | `_EnvManager.CONDA`                         |
| Python (venv/uv) | `python_env:` | `_EnvManager.VIRTUALENV`                    |
| Docker           | `docker_env:` | `_EnvManager.LOCAL`（コンテナ内で直接実行） |

複数の環境定義を同時に記述すると `MlflowException` が発生します。

---

## コアクラス

### `Project` — MLproject の表現

**`mlflow/projects/_project_spec.py:196`**

```python
class Project:
    env_type: str             # "docker_env" / "python_env" / "conda_env"
    env_config_path: str      # 環境設定ファイルのパス
    _entry_points: dict       # {name: EntryPoint}
    docker_env: dict | None   # Docker 設定
    name: str
    databricks_spark_job_spec # Spark Job 設定（Databricks 専用）

    def get_entry_point(self, entry_point):
        # 存在しない場合: ファイル拡張子でコマンドを自動生成
        # .py → "python {entry_point}"
        # .sh → "bash {entry_point}"
        # .R  → "Rscript {entry_point}"
```

### `EntryPoint` — エントリーポイント定義

**`mlflow/projects/_project_spec.py:248`**

```python
class EntryPoint:
    name: str
    parameters: dict[str, Parameter]  # パラメータ定義辞書
    command: str                       # コマンドテンプレート

    def compute_parameters(self, user_parameters, storage_dir):
        """ユーザーパラメータを完全な値に解決"""
        # 必須パラメータチェック
        # デフォルト値の補完
        # path 型の URI ダウンロード
        # 返値: (final_params, extra_params)

    def compute_command(self, user_parameters, storage_dir):
        """パラメータ置換後のコマンド文字列生成"""
        final_params, extra_params = self.compute_parameters(...)
        command = self.command.format(**final_params)
        # extra_params は --key value 形式で追記

    @staticmethod
    def _sanitize_param_dict(param_dict):
        """シェルインジェクション防止のためシェルクォート処理"""
```

### `Parameter` — パラメータ定義

**`mlflow/projects/_project_spec.py:313`**

```python
class Parameter:
    name: str
    type: str     # "string" / "path" / "uri" / "float" / "int"
    default: Any

    def compute_value(self, param_value, storage_dir, key_position):
        # path 型: リモート URI → artifact_utils._download_artifact_from_uri()
        #          ローカルパス → 絶対パス化
        # uri 型:  URI 検証のみ
        # others:  そのまま返却
```

---

## エントリーポイント実装

### `mlflow.run()` — 公開 API

**`mlflow/projects/__init__.py:209`**

```python
def run(
    uri,
    entry_point="main",
    version=None,
    parameters=None,
    docker_args=None,
    experiment_name=None,
    experiment_id=None,
    backend="local",           # "local" / "databricks" / "kubernetes" / プラグイン名
    backend_config=None,
    storage_dir=None,
    synchronous=True,
    run_id=None,               # 既存 Run の再利用
    run_name=None,
    env_manager=None,          # "conda" / "virtualenv" / "uv" / "local"
    build_image=False,
    docker_auth=None,
) -> SubmittedRun:
```

**処理フロー（`__init__.py:209-373`）:**

```
1. backend_config を JSON ファイルまたは dict として解析
2. env_manager の検証
3. Databricks 制約検証（Docker + Databricks の組み合わせ禁止）
4. _resolve_experiment_id()
   ├─ experiment_name 指定 → get_or_create_experiment()
   ├─ experiment_id 指定 → そのまま使用
   └─ デフォルト実験 ID（"0"）を使用
5. _run(uri, experiment_id, ...)
6. synchronous=True → _wait_for(submitted_run)
7. SubmittedRun 返却
```

### `_run()` — バックエンド選択・デリゲータ

**`mlflow/projects/__init__.py:77`**

```python
# backend_config に設定を詰め込む
backend_config[PROJECT_ENV_MANAGER] = env_manager
backend_config[PROJECT_SYNCHRONOUS] = synchronous
backend_config[PROJECT_DOCKER_ARGS] = docker_args
backend_config[PROJECT_STORAGE_DIR] = storage_dir

# backend が local またはプラグインの場合
if backend_name not in {"databricks", "kubernetes"}:
    backend = loader.load_backend(backend_name)
    return backend.run(uri, entry_point, parameters, ...)

# databricks / kubernetes は別ルート
work_dir = fetch_and_validate_project(uri, version, entry_point, parameters)
project = load_project(work_dir)
active_run = get_or_create_run(...)
```

---

## バックエンド実装

### `AbstractBackend` — 拡張インターフェース

**`mlflow/projects/backend/abstract_backend.py`**

```python
@developer_stable
class AbstractBackend:
    @abstractmethod
    def run(self, project_uri, entry_point, params, version,
            backend_config, tracking_uri, experiment_id) -> SubmittedRun:
        """プロジェクト実行。SubmittedRun を返す"""
```

### `LocalBackend` — ローカル実行

**`mlflow/projects/backend/local.py:72`**

```python
class LocalBackend(AbstractBackend):
    def run(self, ...):
        work_dir = fetch_and_validate_project(...)
        project = load_project(work_dir)
        active_run = get_or_create_run(...)

        # 環境セットアップ
        if project.docker_env:
            image = build_docker_image(...)
            command_args += _get_docker_command(...)

        elif env_manager in {VIRTUALENV, UV}:
            activate_cmd = _create_virtualenv(...)
            command_args += [activate_cmd]

        elif env_manager == CONDA:
            conda_env = get_or_create_conda_env(...)
            command_args += conda_env.get_activate_command()

        # コマンド生成と実行
        command_str = command_separator.join(command_args
                      + [get_entry_point_command(...)])

        if synchronous:
            return _run_entry_point(command_str, work_dir, ...)
        else:
            return _invoke_mlflow_run_subprocess(...)
```

**`_run_entry_point()` — 同期実行（`local.py:264`）:**

```python
def _run_entry_point(command, work_dir, experiment_id, run_id):
    env = os.environ.copy()
    env.update(get_run_env_vars(run_id, experiment_id))
    # → MLFLOW_RUN_ID, MLFLOW_TRACKING_URI, MLFLOW_EXPERIMENT_ID を設定

    process = subprocess.Popen(
        ["bash", "-c", command],   # Unix
        # ["cmd", "/c", command],  # Windows
        close_fds=True,
        cwd=work_dir,
        env=env,
    )
    return LocalSubmittedRun(run_id, process)
```

**`_invoke_mlflow_run_subprocess()` — 非同期実行（`local.py:201`）:**

```python
def _invoke_mlflow_run_subprocess(...):
    # 新しい mlflow run コマンドとしてサブプロセス起動
    mlflow_run_arr = _build_mlflow_run_cmd(...)
    # 例: ["mlflow", "run", ".", "-e", "main", "--run-id", <id>,
    #       "--env-manager", "conda", "-P", "alpha=0.5"]

    process = subprocess.Popen(
        mlflow_run_arr,
        env=final_env,
        text=True,
        preexec_fn=os.setsid,  # プロセスグループ化（cancel 用）
    )
    return LocalSubmittedRun(run_id, process)
```

### バックエンドローダー

**`mlflow/projects/backend/loader.py`**

```python
MLFLOW_BACKENDS = {
    "local": LocalBackend,
}
ENTRYPOINT_GROUP_NAME = "mlflow.project_backend"

def load_backend(backend_name):
    # 1. 組み込みバックエンド（"local"）
    if backend_name in MLFLOW_BACKENDS:
        return MLFLOW_BACKENDS[backend_name]()

    # 2. プラグイン（setup.py entry_points）
    entrypoints = get_entry_points(ENTRYPOINT_GROUP_NAME)
    if entrypoint := next((e for e in entrypoints
                           if e.name == backend_name), None):
        return entrypoint.load()()
```

---

## Run 作成と環境変数の受け渡し

### `get_or_create_run()` と `_create_run()`

**`mlflow/projects/utils.py:251`**

```python
def _create_run(uri, experiment_id, work_dir, version, entry_point, parameters):
    # タグ設定
    tags = {
        MLFLOW_USER: _get_user(),
        MLFLOW_SOURCE_NAME: git_url_or_uri,
        MLFLOW_SOURCE_TYPE: SourceType.PROJECT,
        MLFLOW_PROJECT_ENTRY_POINT: entry_point,
        MLFLOW_GIT_COMMIT: get_git_commit(work_dir),
        MLFLOW_GIT_REPO_URL: repo_url,     # Git リポジトリ時のみ
        MLFLOW_GIT_BRANCH: version,         # ブランチ指定時のみ
    }

    active_run = MlflowClient().create_run(experiment_id, tags=tags)

    # パラメータを即座にログ（log_batch で一括送信）
    final_params, extra_params = entry_point_obj.compute_parameters(...)
    params_list = [Param(k, v) for k, v in final_params + extra_params]
    MlflowClient().log_batch(run_id, params=params_list)

    return active_run
```

### `get_run_env_vars()` — プロセスに渡す環境変数

**`mlflow/projects/utils.py:331`**

```python
def get_run_env_vars(run_id, experiment_id):
    return {
        "MLFLOW_RUN_ID":       run_id,
        "MLFLOW_TRACKING_URI": tracking.get_tracking_uri(),
        "MLFLOW_EXPERIMENT_ID": str(experiment_id),
    }
```

子プロセス内の `mlflow.log_metric()` はこれらを参照して自動的に正しい Run に記録します。

---

## SubmittedRun — 実行オブジェクト

**`mlflow/projects/submitted_run.py`**

```python
@developer_stable
class SubmittedRun:
    @abstractmethod
    def wait(self) -> bool:
        """完了待機。成功 → True / 失敗 → False"""

    @abstractmethod
    def get_status(self) -> str:
        """ステータス取得: "SCHEDULED" / "RUNNING" / "FINISHED" / "FAILED" """

    @abstractmethod
    def cancel(self): ...

    @property
    @abstractmethod
    def run_id(self) -> str: ...


class LocalSubmittedRun(SubmittedRun):
    def __init__(self, run_id, command_proc):
        self._run_id = run_id
        self.command_proc = command_proc  # subprocess.Popen

    def wait(self):
        return self.command_proc.wait() == 0  # exit code 0 → True

    def cancel(self):
        # プロセスグループごと SIGTERM
        if self.command_proc.poll() is None:
            os.killpg(self.command_proc.pid, signal.SIGTERM)

    def _get_status(self):
        exit_code = self.command_proc.poll()
        if exit_code is None: return RunStatus.RUNNING
        if exit_code == 0:    return RunStatus.FINISHED
        return RunStatus.FAILED
```

---

## Databricks バックエンド

**`mlflow/projects/databricks.py`**

```
_run() [__init__.py]
├─ プロジェクトを DBFS にアップロード
│   └─ _upload_project_to_dbfs() → TAR 圧縮 → DBFS 配置
│
├─ IF databricks_spark_job_spec:
│   └─ run_databricks_spark_job()  ← Databricks Spark Submit Job
│
└─ ELSE:
    └─ run_databricks()
       ├─ _get_databricks_run_cmd() → ["mlflow", "run", <dbfs_path>, ...]
       └─ _run_shell_command_job()  ← Databricks Jobs API (Shell Task)

返値: DatabricksSubmittedRun(db_run_id, mlflow_run_id, job_runner)
  └─ wait(): ポーリング間隔 30秒（POLL_STATUS_INTERVAL）
```

**DBFS パス構造:**

```
/databricks/mlflow/
├── project-tars/           ← TAR アーカイブ
└── projects/<run_id>/      ← 展開先
```

---

## Kubernetes バックエンド

**`mlflow/projects/kubernetes.py`**

```
_run() [__init__.py]
├─ build_docker_image() ← Docker ビルド（docker_env が必須）
├─ push_image_to_registry() ← レジストリへプッシュ
├─ run_kubernetes_job()
│   ├─ _get_kubernetes_job_definition()
│   │   ├─ ユーザー提供の job_template を元に
│   │   ├─ image + command + env_vars を注入
│   │   └─ Job 定義 YAML を生成
│   │
│   ├─ kubernetes.client.BatchV1Api().create_namespaced_job()
│   └─ KubernetesSubmittedRun(run_id, job_name, namespace)
│       └─ wait(): ポーリング間隔 5秒（POLL_STATUS_INTERVAL）
```

---

## パラメータ解決の詳細

```
MLproject:
  entry_points:
    train:
      parameters:
        alpha: {type: float, default: 0.5}
        data:  {type: path,  default: "data/train.csv"}
      command: "python train.py --alpha {alpha} --data {data}"

mlflow.run(".", parameters={"alpha": 0.1, "data": "s3://bucket/data.csv"})

  ↓ EntryPoint.compute_parameters()

  Parameter("alpha").compute_value("0.1", ...)
    → type="float" → "0.1"

  Parameter("data").compute_value("s3://bucket/data.csv", storage_dir)
    → type="path" かつ リモート URI
    → artifact_utils._download_artifact_from_uri(uri, output_path=storage_dir/param_0/)
    → "/tmp/mlflow_storage/param_0/data.csv"

  ↓ EntryPoint._sanitize_param_dict()
  → シェルクォート処理

  ↓ EntryPoint.compute_command()
  → "python train.py --alpha 0.1 --data /tmp/mlflow_storage/param_0/data.csv"
```

---

## 完全なデータフロー（ローカル同期実行）

```
mlflow.run(".", parameters={"alpha": 0.5}, backend="local", synchronous=True)
  │
  ├─ _resolve_experiment_id() → experiment_id
  │
  ├─ _run(uri=".", ...)
  │   ├─ LocalBackend().run(".", "main", {"alpha": 0.5}, ...)
  │   │   │
  │   │   ├─ fetch_and_validate_project(".") → work_dir
  │   │   │
  │   │   ├─ load_project(work_dir)
  │   │   │   └─ MLproject YAML 解析 → Project(entry_points={...})
  │   │   │
  │   │   ├─ get_or_create_run(None, ".", experiment_id, ...)
  │   │   │   └─ _create_run()
  │   │   │       ├─ MlflowClient().create_run(experiment_id, tags)
  │   │   │       └─ log_batch(run_id, params=[Param("alpha", "0.5")])
  │   │   │
  │   │   ├─ env_manager="conda":
  │   │   │   └─ get_or_create_conda_env(conda.yaml)
  │   │   │       → command_args = ["conda", "run", "-n", "my_env"]
  │   │   │
  │   │   ├─ get_entry_point_command(work_dir, "main", {"alpha": "0.5"}, ...)
  │   │   │   └─ "python train.py --alpha 0.5"
  │   │   │
  │   │   ├─ command_str = "conda run -n my_env python train.py --alpha 0.5"
  │   │   │
  │   │   └─ _run_entry_point(command_str, work_dir, experiment_id, run_id)
  │   │       ├─ env["MLFLOW_RUN_ID"] = run_id
  │   │       ├─ env["MLFLOW_TRACKING_URI"] = "http://localhost:5000"
  │   │       ├─ env["MLFLOW_EXPERIMENT_ID"] = experiment_id
  │   │       ├─ subprocess.Popen(["bash", "-c", command_str], env=env)
  │   │       └─ LocalSubmittedRun(run_id, process)
  │   │
  │   └─ SubmittedRun 返却
  │
  ├─ _wait_for(submitted_run)
  │   └─ submitted_run.wait() → process.wait() == 0
  │
  └─ _maybe_set_run_terminated()
      └─ MlflowClient().set_terminated(run_id, "FINISHED" or "FAILED")

[子プロセス内: train.py]
  mlflow.log_metric("rmse", 0.1)
    → MLFLOW_RUN_ID 環境変数を参照 → 正しい Run に記録
```

---

## プラグインシステム

カスタムバックエンドを `entry_points` で登録：

```python
# setup.py
setup(
    entry_points={
        "mlflow.project_backend": [
            "my_backend = my_package:MyBackend",
        ]
    }
)

# 使用
mlflow.run(uri, backend="my_backend", backend_config={...})
```

`MyBackend` は `AbstractBackend.run()` を実装して `SubmittedRun` を返します。

---

## 重要な定数・設定キー

**`mlflow/projects/utils.py:32`**

```python
PROJECT_ENV_MANAGER = "ENV_MANAGER"
PROJECT_SYNCHRONOUS  = "SYNCHRONOUS"
PROJECT_DOCKER_ARGS  = "DOCKER_ARGS"
PROJECT_STORAGE_DIR  = "STORAGE_DIR"
PROJECT_BUILD_IMAGE  = "build_image"
PROJECT_DOCKER_AUTH  = "docker_auth"
MLFLOW_DOCKER_WORKDIR_PATH = "/mlflow/projects/code/"
```

**Databricks（`databricks.py:31`）:**

```python
DB_CONTAINER_BASE    = "/databricks/mlflow"
DB_TARFILE_BASE      = "/databricks/mlflow/project-tars"
POLL_STATUS_INTERVAL = 30  # 秒
```

**Kubernetes（`kubernetes.py`）:**

```python
POLL_STATUS_INTERVAL = 5  # 秒
```

---

## 関連ドキュメント

- [architecture.md](architecture.md) — Fluent API と Projects の位置づけ
- [tracking.md](tracking.md) — run_id・experiment_id の詳細管理
- [artifacts.md](artifacts.md) — path 型パラメータのダウンロード先（Artifact Store）
