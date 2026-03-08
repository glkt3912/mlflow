# MLflow Artifact Store

## 1. 概念（1行サマリー + 設計思想）

Artifact Store は **URI スキームから実装を動的に選択する Registry パターン**で、
ローカルファイルシステムから S3 / GCS / Azure / HTTP まで 12+ バックエンドを統一 API で扱う。
マルチパートアップロード・並列ダウンロード・非同期ロギングを共通基底クラスで提供する。

---

## 2. 全体処理フロー

### 2-1. コンポーネント構成

```mermaid
graph TD
    U["mlflow.log_artifact()"] --> F["fluent.py:1504"]
    F --> C["MlflowClient.log_artifact()<br/>client.py:2721"]
    C --> T["TrackingServiceClient.log_artifact()<br/>_tracking_service/client.py:661"]
    T --> R["ArtifactRepositoryRegistry<br/>artifact_repository_registry.py"]
    R --> L["LocalArtifactRepository<br/>file://"]
    R --> S["S3ArtifactRepository<br/>s3://"]
    R --> G["GCSArtifactRepository<br/>gs://"]
    R --> A["AzureBlobArtifactRepository<br/>wasbs://"]
    R --> H["HttpArtifactRepository<br/>http(s)://"]
    R --> D["DatabricksArtifactRepository<br/>dbfs://"]
```

### 2-2. `mlflow.log_artifact()` から Storage まで

```mermaid
sequenceDiagram
    participant U as ユーザーコード
    participant F as fluent.py
    participant C as MlflowClient
    participant T as TrackingServiceClient
    participant R as Registry
    participant S as Storage

    U->>F: mlflow.log_artifact(local_path)
    F->>C: MlflowClient().log_artifact(run_id, local_path)
    C->>T: _tracking_client.log_artifact(run_id, local_path)
    T->>T: _get_artifact_repo(run_id) [OrderedDict キャッシュ]
    T->>C: get_run(run_id) → artifact_uri 取得
    T->>R: get_artifact_repository(artifact_uri)
    R->>R: URI スキームで実装クラスを選択
    R-->>T: ArtifactRepository インスタンス
    T->>S: artifact_repo.log_artifact(local_path)
    S-->>U: 完了
```

### 2-3. マルチパートアップロードフロー

```mermaid
sequenceDiagram
    participant R as ArtifactRepository
    participant B as Backend(S3/GCS/Azure)
    participant W as Worker Threads

    R->>R: file_size >= threshold?
    R->>B: create_multipart_upload() → upload_id + presigned URLs[]
    R->>W: ThreadPool: 各パートを PUT（並列）
    W->>B: PUT presigned URL（チャンクデータ）
    B-->>W: ETag（パート完了確認）
    W-->>R: MultipartUploadPart[]
    R->>B: complete_multipart_upload(upload_id, parts[])
    B-->>R: 完了（単一オブジェクトとして統合）
```

---

## 3. 実装詳細

### 3-1. 抽象基底クラス (`mlflow/store/artifact/artifact_repo.py`)

**510 行。全バックエンドが継承する。**

**初期化 (81行):**

```python
ArtifactRepository.__init__(artifact_uri, tracking_uri=None, registry_uri=None)
```

- `ThreadPoolExecutor` を作成（最大ワーカー数: `min(cpu_count × 2, 20)`、デフォルト上限 20）
- `AsyncArtifactsLoggingQueue` を作成（非同期ロギング用）

**主要メソッド:**

| メソッド                | 行  | 説明                                                              |
| ----------------------- | --- | ----------------------------------------------------------------- |
| `log_artifact()`        | 128 | 【abstract】単一ファイルを記録                                    |
| `log_artifacts()`       | 167 | 【abstract】ディレクトリを再帰記録                                |
| `list_artifacts()`      | 179 | 【abstract】FileInfo リストを返す                                 |
| `_download_file()`      | 349 | 【abstract】単一ファイルをダウンロード                            |
| `download_artifacts()`  | 243 | ThreadPoolExecutor で並列ダウンロード                             |
| `_log_artifact_async()` | 140 | AsyncArtifactsLoggingQueue で非同期記録                           |
| `delete_artifacts()`    | 360 | アーティファクト削除                                              |
| `upload_trace_data()`   | 397 | Trace データをアップロード                                        |
| `download_trace_data()` | 376 | Trace データをダウンロード（MlflowTraceDataNotFound / Corrupted） |

**Mixin クラス:**

- **`MultipartUploadMixin`** (429行): `create_multipart_upload()` / `complete_multipart_upload()` / `abort_multipart_upload()` の抽象定義
- **`MultipartDownloadMixin`** (484行): `get_download_presigned_url()` の抽象定義

### 3-2. ArtifactRepositoryRegistry (`mlflow/store/artifact/artifact_repository_registry.py`)

**171 行。URI スキームから Repository 実装を選択する。**

**`get_artifact_repository(artifact_uri)` (59行) の処理:**

1. `get_uri_scheme(artifact_uri)` でスキーム抽出
2. `_registry` 辞書でクラスを検索
3. `RepositoryClass(artifact_uri, tracking_uri=..., registry_uri=...)` でインスタンス生成
4. Databricks 環境ではワークスペースフィルタリングを適用

**URI スキーム → 実装マッピング:**

| URI スキーム          | 実装クラス                        | バックエンド                    |
| --------------------- | --------------------------------- | ------------------------------- |
| `""` / `file://`      | `LocalArtifactRepository`         | ローカル FS                     |
| `s3://`               | `S3ArtifactRepository`            | Amazon S3                       |
| `r2://`               | `R2ArtifactRepository`            | Cloudflare R2                   |
| `b2://`               | `B2ArtifactRepository`            | Backblaze B2                    |
| `gs://`               | `GCSArtifactRepository`           | Google Cloud Storage            |
| `wasbs://`            | `AzureBlobArtifactRepository`     | Azure Blob Storage              |
| `abfss://`            | `AzureDataLakeArtifactRepository` | Azure Data Lake                 |
| `ftp://`              | `FTPArtifactRepository`           | FTP                             |
| `sftp://`             | `SFTPArtifactRepository`          | SFTP                            |
| `dbfs://`             | `dbfs_artifact_repo_factory()`    | Databricks DBFS / UC Volumes    |
| `hdfs://` `viewfs://` | `HdfsArtifactRepository`          | HDFS                            |
| `runs://`             | `RunsArtifactRepository`          | Runs メタリポジトリ             |
| `models://`           | `ModelsArtifactRepository`        | Model Registry プロキシ         |
| `http://` `https://`  | `HttpArtifactRepository`          | MLflow Tracking Server プロキシ |
| `mlflow-artifacts://` | `MlflowArtifactsRepository`       | MLflow Artifacts Server         |

**エントリーポイント拡張 (46行):** `mlflow.artifact_repository` エントリーポイントでサードパーティ実装を追加可能。

### 3-3. ローカル実装 (`local_artifact_repo.py`, 143行)

- `log_artifact()`: `shutil.copy2()` でコピー
- `log_artifacts()`: `shutil_copytree()` で再帰コピー
- `download_artifacts()`: `dst_path=None` なら絶対パスをそのまま返す（コピー不要）
- ネットワーク I/O なし、最速

### 3-4. S3 実装 (`s3_artifact_repo.py`, 約 620 行)

**継承:** `ArtifactRepository` + `MultipartUploadMixin` + `MultipartDownloadMixin`

**クライアントキャッシュ (51行):** LRU キャッシュ（maxsize=64）+ 300 秒でキャッシュ無効化

**マルチパートアップロード (456行):**

```
create_multipart_upload()
  → boto3.create_multipart_upload()
  → boto3.generate_presigned_url("upload_part") × num_parts
  → 各パートを PUT（ThreadPoolExecutor）
  → boto3.complete_multipart_upload(parts=[{PartNumber, ETag}])
```

**ダウンロード:** `boto3.generate_presigned_url("get_object")` で Presigned URL を生成

**主要環境変数:**

| 変数                                  | 説明                            |
| ------------------------------------- | ------------------------------- |
| `MLFLOW_S3_ENDPOINT_URL`              | カスタム S3 互換エンドポイント  |
| `MLFLOW_S3_IGNORE_TLS`                | TLS 検証無効化                  |
| `MLFLOW_S3_UPLOAD_EXTRA_ARGS`         | S3 アップロード追加引数（JSON） |
| `MLFLOW_BOTO_CLIENT_ADDRESSING_STYLE` | `path` or `virtual`             |

### 3-5. GCS 実装 (`gcs_artifact_repo.py`, 約 310 行)

**継承:** `ArtifactRepository` + `MultipartUploadMixin`

- `log_artifact()`: `gcs_bucket.blob().upload_from_filename()`
- 認証失敗時は `_retry_with_new_creds()` で自動リトライ（認証情報リフレッシュ）
- マルチパート: `XMLMPUContainer.initiate()` → Signed URL → `finalize()`
- 要求バージョン: `google-cloud-storage >= 2.12.0`

### 3-6. Azure Blob 実装 (`azure_blob_artifact_repo.py`, 約 280 行)

**URI 形式:** `wasbs://container@account.blob.core.windows.net/path`

**認証:** 接続文字列 / アクセスキー / `DefaultAzureCredential` を自動選択

**マルチパート（ブロック方式）:**

- S3/GCS と異なり「ブロック ID」方式
- 各パートを SAS トークン付き URL に PUT → `commit_block_list()` で確定
- `abort_multipart_upload()` は No-op（ブロックは 7 日後に自動削除）

### 3-7. HTTP 実装 (`http_artifact_repo.py`, 約 380 行)

**MLflow Tracking Server の Artifact プロキシ向け。**

**`log_artifact()` (70行):**

- `file_size >= MLFLOW_MULTIPART_UPLOAD_MINIMUM_FILE_SIZE` (デフォルト 500MB) なら マルチパート
- それ以外は単一 PUT

**マルチパート:**

```
POST /mlflow-artifacts/mpu/create → presigned URL[]
PUT presigned URL × N (ThreadPool)
POST /mlflow-artifacts/mpu/complete
（失敗時: POST /mlflow-artifacts/mpu/abort）
```

**マルチパートダウンロード (150行):**

- `GET /mlflow-artifacts/presigned` → Presigned Download URL
- Range リクエストで並列ダウンロード（3回リトライ付き）

### 3-8. Fluent / Client API

**`mlflow.log_artifact()` (fluent.py:1504):**

```python
def log_artifact(local_path, artifact_path=None, run_id=None):
    # アクティブ Run を取得 or 引数の run_id を使用
    # → MlflowClient().log_artifact(run_id, local_path, artifact_path)
```

**`MlflowClient.log_artifact()` (client.py:2721):**

- `TRACE_REQUEST_ID_PREFIX` で始まる `run_id` は拒否（Trace との混同を防止）
- `_tracking_client.log_artifact()` に委譲

**`TrackingServiceClient` のキャッシュ (\_tracking_service/client.py:631):**

```python
# OrderedDict キャッシュ（最大 1024 エントリー）
def _get_artifact_repo(run_id):
    if run_id in self._artifact_repos:
        return self._artifact_repos[run_id]
    run = self.get_run(run_id)
    artifact_uri = run.info.artifact_uri
    repo = get_artifact_repository(artifact_uri, tracking_uri=self.tracking_uri)
    self._artifact_repos[run_id] = repo
    return repo
```

### 3-9. 主要エンティティ

**`MultipartUploadCredential`:** `url`（Presigned URL）+ `part_number` + `headers`

**`MultipartUploadPart`:** `part_number` + `etag` + `url`（完了時に送信）

**`CreateMultipartUploadResponse`:** `upload_id`（S3/GCS のみ、Azure は None）+ `credentials[]`

**`PresignedDownloadUrlResponse`:** `url` + `headers` + `file_size`

---

## 4. 設計の Why

### なぜ Registry パターンで実装を選択するか

URI スキームを変えるだけでバックエンドを切り替えられる。
`mlflow server --artifact-destination s3://bucket` のように起動時引数で指定できるため、
アプリコードを変更せずに本番環境に対応できる。

### なぜ ThreadPoolExecutor で並列化するか

大量ファイルのアップロード・ダウンロードでは I/O バウンドな処理が多い。
スレッドプールで並列化することでネットワーク待ち時間を重ねられる。
最大 20 スレッド（CPU 数 × 2）に制限し、サーバー側への過負荷を防ぐ。

### なぜマルチパートアップロードが必要か

大容量モデルファイル（数 GB）を単一リクエストで送ると:

- タイムアウトリスクが高い
- 失敗時にゼロからやり直しになる
  マルチパートなら各パートを並列アップロードし、失敗パートだけ再送できる。

### なぜ Azure だけ「ブロック方式」か

Azure Blob Storage は S3/GCS のような MPU API を持たず、
「ブロック ID」を PUT してから `commit_block_list()` で確定する独自 API。
`abort_multipart_upload()` は No-op とし、Azure 側の自動 GC に任せる（7 日後削除）。

### なぜ Artifact Repo をキャッシュするか

同じ Run への複数 `log_artifact()` 呼び出しごとに、
`get_run()` → URI パース → クラスインスタンス化 → 認証情報取得をするのは高コスト。
`OrderedDict` に最大 1024 エントリーキャッシュして再利用する。

---

## 5. 障害・エラーハンドリング観点

### 主なエラーと対処

| 状況                     | 例外                                             | 対処                                         |
| ------------------------ | ------------------------------------------------ | -------------------------------------------- |
| Trace データが存在しない | `MlflowTraceDataNotFound`                        | キャッシュ → Store フォールバック            |
| Trace JSON 破損          | `MlflowTraceDataCorrupted`                       | ログ出力後に再取得                           |
| マルチパート非対応       | `_UnsupportedMultipartUploadException`           | 単一パートアップロードへフォールバック       |
| S3 エラー                | Boto3 例外 → `BOTO_TO_MLFLOW_ERROR` でマッピング | MlflowException として再 raise               |
| GCS 認証期限切れ         | `_retry_with_new_creds()` で自動リフレッシュ     | 最大 N 回リトライ                            |
| チャンクダウンロード失敗 | 指数バックオフで 3 回リトライ                    | `MLFLOW_HTTP_REQUEST_MAX_RETRIES` で設定可能 |
| GCS バージョン不足       | `ImportError`                                    | `google-cloud-storage >= 2.12.0` が必要      |

### マルチパートアップロード中断

```python
try:
    parts = _upload_all_parts(...)   # ThreadPool で並列アップロード
    complete_multipart_upload(...)
except Exception:
    abort_multipart_upload(...)       # 必ず中断（S3/GCS のみ）
    raise MlflowException(...)
```

Azure は `abort_multipart_upload()` が No-op なので、失敗ブロックは自動削除に任せる。

---

## 6. 主要な環境変数

| 変数                                        | デフォルト | 説明                                  |
| ------------------------------------------- | ---------- | ------------------------------------- |
| `MLFLOW_ARTIFACT_UPLOAD_DOWNLOAD_TIMEOUT`   | 600 秒     | アップロード/ダウンロードタイムアウト |
| `MLFLOW_ENABLE_PROXY_MULTIPART_UPLOAD`      | false      | HTTP マルチパートアップロード有効化   |
| `MLFLOW_MULTIPART_UPLOAD_MINIMUM_FILE_SIZE` | 500MB      | マルチパート閾値                      |
| `MLFLOW_MULTIPART_UPLOAD_CHUNK_SIZE`        | 128MB      | チャンクサイズ                        |
| `MLFLOW_ENABLE_MULTIPART_DOWNLOAD`          | false      | Presigned URL ダウンロード有効化      |
| `MLFLOW_MULTIPART_DOWNLOAD_CHUNK_SIZE`      | 128MB      | ダウンロードチャンクサイズ            |
| `MLFLOW_S3_ENDPOINT_URL`                    | —          | カスタム S3 互換エンドポイント        |
| `MLFLOW_GCS_UPLOAD_CHUNK_SIZE`              | 10MB       | GCS アップロードチャンクサイズ        |
| `MLFLOW_HTTP_REQUEST_MAX_RETRIES`           | 3          | HTTP リトライ回数                     |

---

## 関連ファイル

- `mlflow/store/artifact/artifact_repo.py` — 抽象基底クラス（510行）
- `mlflow/store/artifact/artifact_repository_registry.py` — URI → 実装の選択
- `mlflow/store/artifact/local_artifact_repo.py` — ローカル FS（143行）
- `mlflow/store/artifact/s3_artifact_repo.py` — S3（約620行）
- `mlflow/store/artifact/gcs_artifact_repo.py` — GCS（約310行）
- `mlflow/store/artifact/azure_blob_artifact_repo.py` — Azure Blob（約280行）
- `mlflow/store/artifact/azure_data_lake_artifact_repo.py` — Azure Data Lake
- `mlflow/store/artifact/http_artifact_repo.py` — HTTP プロキシ（約380行）
- `mlflow/store/artifact/databricks_artifact_repo.py` — Databricks
- `mlflow/tracking/artifact_utils.py` — URI → ローカルパス変換ユーティリティ
- `mlflow/tracking/fluent.py` — `log_artifact()` / `log_artifacts()` (1504行〜)
- `mlflow/tracking/client.py` — `MlflowClient.log_artifact()` (2721行〜)
- `mlflow/tracking/_tracking_service/client.py` — リポジトリキャッシュ (631行〜)
- `mlflow/entities/multipart_upload.py` — MPU 関連エンティティ
- `mlflow/entities/presigned_download.py` — Presigned Download URL エンティティ
