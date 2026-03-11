# MLflow 運用設計ガイド — 本番環境構築

> PostgreSQL + S3 構成、認証、マルチユーザー対応など、
> 本番環境で MLflow を安定稼働させるための設計・設定ガイドです。
> NestJS アプリの本番運用経験を持つ人向けに解説します。

---

## ローカル開発 vs 本番の差

```
ローカル開発                    本番
────────────────────────────────────────────────
SQLite (単一ファイル)      →  PostgreSQL（HA 構成）
ローカルディスク            →  S3 / GCS / Azure Blob
認証なし                   →  Basic 認証 / OAuth / IAM
シングルプロセス            →  Gunicorn + Uvicorn（マルチワーカー）
手動起動                   →  Docker / Kubernetes / systemd
```

---

## 推奨アーキテクチャ（AWS 構成例）

```
                    Internet
                        │
                   [ALB / Nginx]        ← TLS 終端・認証
                        │
              ┌─────────┴─────────┐
              │   MLflow Server   │     ← ECS / EC2 / Pod
              │  (Gunicorn + UV)  │
              └─────────┬─────────┘
                        │
          ┌─────────────┼─────────────┐
          │             │             │
    [PostgreSQL]   [S3 Bucket]   [ECR/Model]
    Backend Store  Artifact Store  (オプション)
    RDS Multi-AZ   s3://ml-bucket/
```

NestJS の本番構成（ALB → ECS → RDS + S3）とほぼ同じ構造です。

---

## 1. PostgreSQL バックエンド設定

### 接続文字列

```bash
# 基本形式（SQLAlchemy URI）
--backend-store-uri postgresql://user:pass@host:5432/mlflow

# SSL 必須
--backend-store-uri postgresql://user:pass@host:5432/mlflow?sslmode=require

# 環境変数で渡す（推奨）
export MLFLOW_BACKEND_STORE_URI="postgresql://user:pass@host:5432/mlflow"
mlflow server --backend-store-uri $MLFLOW_BACKEND_STORE_URI
```

### DB 初期化

MLflow は起動時に自動で Alembic マイグレーションを実行します（`alembic upgrade head`）。
手動実行する場合：

```bash
uv run mlflow db upgrade postgresql://user:pass@host:5432/mlflow
```

### コネクションプール設定

```bash
# Gunicorn 4 ワーカー × DB コネクション = コネクション数が増える
# PostgreSQL の max_connections に注意（デフォルト 100）
mlflow server \
  --backend-store-uri "postgresql://...?pool_size=5&max_overflow=10" \
  --workers 4
```

NestJS の TypeORM `connectionLimit` に相当します。

### RDS 推奨設定

```
インスタンス: db.t3.medium 以上
ストレージ: gp3、100GB 以上（Metric/Tag は小さいが Run 数が多くなる）
Multi-AZ: 有効（フェイルオーバー対応）
バックアップ: 7 日以上
```

---

## 2. S3 アーティファクトストア設定

### 基本設定

```bash
mlflow server \
  --backend-store-uri postgresql://... \
  --default-artifact-root s3://my-mlflow-bucket/artifacts \
  --host 0.0.0.0 \
  --port 5000
```

### IAM ポリシー（EC2 / ECS に付与するロール）

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:DeleteObject",
        "s3:ListBucket",
        "s3:GetBucketLocation"
      ],
      "Resource": [
        "arn:aws:s3:::my-mlflow-bucket",
        "arn:aws:s3:::my-mlflow-bucket/*"
      ]
    }
  ]
}
```

### S3 バケット設定

```
バケット名: my-mlflow-bucket
リージョン: ap-northeast-1（MLflow サーバーと同じリージョン推奨）
バージョニング: 有効（モデルの誤削除対策）
ライフサイクル: 古い実験のアーティファクトを Glacier に移動（コスト削減）
暗号化: SSE-S3 または SSE-KMS
```

### クライアント側の設定

MLflow クライアント（学習スクリプト）が S3 に直接アクセスします：

```bash
# クライアント環境に必要
pip install mlflow[aws]  # boto3 を含む

# または
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=ap-northeast-1
MLFLOW_TRACKING_URI=http://mlflow-server:5000
```

---

## 3. サーバー起動設定

### Gunicorn + Uvicorn（本番推奨）

```bash
# ワーカー数の目安: CPU コア数 × 2 + 1
gunicorn \
  --workers 4 \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:5000 \
  --timeout 120 \
  --keepalive 5 \
  --access-logfile /var/log/mlflow/access.log \
  --error-logfile /var/log/mlflow/error.log \
  mlflow.server:app
```

NestJS の `pm2 --instances 4` や `cluster` モードに相当します。

### 環境変数まとめ

```bash
# 必須
MLFLOW_BACKEND_STORE_URI=postgresql://user:pass@rds-host:5432/mlflow
MLFLOW_DEFAULT_ARTIFACT_ROOT=s3://my-mlflow-bucket/artifacts

# セキュリティ
MLFLOW_TRACKING_SERVER_CERT_PATH=/etc/ssl/server.crt  # TLS（Nginx に任せるなら不要）

# パフォーマンス
MLFLOW_GUNICORN_OPTS="--workers 4 --timeout 120"

# ログ
MLFLOW_LOGGING_LEVEL=INFO   # DEBUG にするとうるさい
```

---

## 4. 認証・認可

### 4-1. Basic 認証（組み込み機能）

MLflow 2.x 以降に組み込み認証があります：

```bash
mlflow server \
  --app-name basic-auth \
  --backend-store-uri postgresql://... \
  --default-artifact-root s3://...
```

```bash
# 管理者ユーザー作成（初回のみ）
mlflow.server.auth.create_admin_user \
  --username admin \
  --password secret

# 環境変数でも設定可能
MLFLOW_AUTH_CONFIG_PATH=/etc/mlflow/auth.ini
```

```ini
# auth.ini
[mlflow]
default_permission = READ
database_uri = postgresql://user:pass@host/mlflow_auth
admin_username = admin
admin_password = secret
```

**ユーザー管理 API:**

```bash
# ユーザー作成
curl -X POST http://admin:secret@mlflow-server:5000/api/2.0/mlflow/users/create \
  -H "Content-Type: application/json" \
  -d '{"username": "data-scientist", "password": "pw123"}'

# 実験へのアクセス権限付与
curl -X POST http://admin:secret@mlflow-server:5000/api/2.0/mlflow/experiments/permissions/create \
  -d '{"experiment_id": "1", "username": "data-scientist", "permission": "EDIT"}'
```

**権限レベル:**

| 権限 | 読み取り | 書き込み | 削除 | 管理 |
| ---- | -------- | -------- | ---- | ---- |
| READ | ✅ | ❌ | ❌ | ❌ |
| EDIT | ✅ | ✅ | ❌ | ❌ |
| MANAGE | ✅ | ✅ | ✅ | ✅ |
| NO_PERMISSIONS | ❌ | ❌ | ❌ | ❌ |

### 4-2. Nginx リバースプロキシ経由の認証

```nginx
# /etc/nginx/conf.d/mlflow.conf
upstream mlflow {
    server 127.0.0.1:5000;
    keepalive 32;
}

server {
    listen 443 ssl;
    server_name mlflow.example.com;

    ssl_certificate     /etc/ssl/certs/server.crt;
    ssl_certificate_key /etc/ssl/private/server.key;

    # Basic 認証（シンプルな場合）
    auth_basic "MLflow";
    auth_basic_user_file /etc/nginx/.htpasswd;

    location / {
        proxy_pass http://mlflow;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # アップロードサイズ（モデルファイルが大きい場合）
        client_max_body_size 500m;
        proxy_read_timeout 300s;
    }
}
```

### 4-3. Databricks / AWS IAM との統合

Databricks Unity Catalog を Model Registry として使う場合：

```bash
export MLFLOW_TRACKING_URI=databricks
export MLFLOW_REGISTRY_URI=databricks-uc
export DATABRICKS_HOST=https://your-workspace.databricks.com
export DATABRICKS_TOKEN=dapi...
```

---

## 5. Docker 構成

### Dockerfile

```dockerfile
FROM python:3.11-slim

RUN pip install mlflow[extras] gunicorn psycopg2-binary boto3

# MLflow が書き込むディレクトリ
RUN mkdir -p /mlflow/logs
WORKDIR /mlflow

ENV MLFLOW_BACKEND_STORE_URI=""
ENV MLFLOW_DEFAULT_ARTIFACT_ROOT=""

EXPOSE 5000

CMD gunicorn \
  --workers ${GUNICORN_WORKERS:-4} \
  --worker-class uvicorn.workers.UvicornWorker \
  --bind 0.0.0.0:5000 \
  --timeout 120 \
  --access-logfile - \
  --error-logfile - \
  mlflow.server:app
```

### docker-compose.yml（開発〜ステージング）

```yaml
version: "3.9"

services:
  mlflow:
    build: .
    ports:
      - "5000:5000"
    environment:
      MLFLOW_BACKEND_STORE_URI: postgresql://mlflow:secret@postgres:5432/mlflow
      MLFLOW_DEFAULT_ARTIFACT_ROOT: s3://my-bucket/mlflow
      AWS_ACCESS_KEY_ID: ${AWS_ACCESS_KEY_ID}
      AWS_SECRET_ACCESS_KEY: ${AWS_SECRET_ACCESS_KEY}
      AWS_DEFAULT_REGION: ap-northeast-1
      GUNICORN_WORKERS: "2"
    depends_on:
      postgres:
        condition: service_healthy
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: mlflow
      POSTGRES_USER: mlflow
      POSTGRES_PASSWORD: secret
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U mlflow"]
      interval: 10s
      timeout: 5s
      retries: 5

  nginx:
    image: nginx:alpine
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
      - ./ssl:/etc/ssl:ro
    depends_on:
      - mlflow

volumes:
  postgres_data:
```

---

## 6. Kubernetes 構成

### Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mlflow-server
  namespace: mlops
spec:
  replicas: 2
  selector:
    matchLabels:
      app: mlflow-server
  template:
    metadata:
      labels:
        app: mlflow-server
    spec:
      serviceAccountName: mlflow-sa  # S3 アクセス用 IAM Role for SA
      containers:
        - name: mlflow
          image: my-registry/mlflow:2.x.x
          ports:
            - containerPort: 5000
          env:
            - name: MLFLOW_BACKEND_STORE_URI
              valueFrom:
                secretKeyRef:
                  name: mlflow-secrets
                  key: database-url
            - name: MLFLOW_DEFAULT_ARTIFACT_ROOT
              value: s3://my-mlflow-bucket/artifacts
          resources:
            requests:
              memory: "512Mi"
              cpu: "250m"
            limits:
              memory: "2Gi"
              cpu: "1000m"
          livenessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 30
            periodSeconds: 30
          readinessProbe:
            httpGet:
              path: /health
              port: 5000
            initialDelaySeconds: 10
            periodSeconds: 10
---
apiVersion: v1
kind: Service
metadata:
  name: mlflow-service
  namespace: mlops
spec:
  selector:
    app: mlflow-server
  ports:
    - port: 5000
      targetPort: 5000
---
# S3 アクセス用 ServiceAccount（IRSA）
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mlflow-sa
  namespace: mlops
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789:role/mlflow-s3-role
```

### Secret 管理

```bash
# DB 接続文字列を Secret に格納
kubectl create secret generic mlflow-secrets \
  --namespace mlops \
  --from-literal=database-url="postgresql://user:pass@rds-host:5432/mlflow"
```

---

## 7. マルチユーザー・チーム運用

### 実験の命名規則

```python
# チーム / プロジェクト / モデル 階層で管理
mlflow.set_experiment("/team-nlp/rag-chatbot/retriever")
mlflow.set_experiment("/team-cv/detection/yolo")
mlflow.set_experiment("/team-nlp/rag-chatbot/generator")
```

NestJS プロジェクトの Namespace 分割と同じ発想です。

### タグによる管理

```python
with mlflow.start_run(tags={
    "team": "nlp",
    "project": "rag-chatbot",
    "env": "staging",
    "triggered_by": "ci",          # CI から実行されたか
    "git_branch": "feat/new-model",
    "author": "engineer@example.com",
}) as run:
    ...
```

### Run の検索・フィルタリング

```python
client = mlflow.MlflowClient()

# 特定チームの最近の Run を取得
runs = client.search_runs(
    experiment_ids=["1", "2", "3"],
    filter_string="tags.team = 'nlp' AND metrics.accuracy > 0.9",
    order_by=["start_time DESC"],
    max_results=20,
)
```

---

## 8. モデルの CI/CD パイプライン

### 典型的なフロー

```
開発者が train.py を実行
        │
        ▼
mlflow.log_model() → S3 に保存
mlflow.register_model() → Registry に登録（staging）
        │
        ▼ GitHub Actions / GitLab CI
自動評価スクリプト実行
  if score > threshold:
      client.set_registered_model_alias("model", "production", version)
        │
        ▼
推論 API が "models:/model@production" をロード
        │
        ▼ デプロイ完了
```

### GitHub Actions 例

```yaml
# .github/workflows/train-and-register.yml
name: Train and Register Model

on:
  push:
    branches: [main]

jobs:
  train:
    runs-on: ubuntu-latest
    env:
      MLFLOW_TRACKING_URI: ${{ secrets.MLFLOW_TRACKING_URI }}
      AWS_ACCESS_KEY_ID: ${{ secrets.AWS_ACCESS_KEY_ID }}
      AWS_SECRET_ACCESS_KEY: ${{ secrets.AWS_SECRET_ACCESS_KEY }}

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.11"

      - name: Install dependencies
        run: pip install -r requirements.txt

      - name: Train model
        run: python train.py

      - name: Evaluate and promote
        run: python scripts/evaluate_and_promote.py
```

```python
# scripts/evaluate_and_promote.py
import mlflow

client = mlflow.MlflowClient()

# 最新バージョンを取得
versions = client.search_model_versions("name='my-model'")
latest = sorted(versions, key=lambda v: int(v.version))[-1]

# 評価
run = client.get_run(latest.run_id)
accuracy = run.data.metrics["accuracy"]

if accuracy >= 0.95:
    client.set_registered_model_alias("my-model", "production", latest.version)
    print(f"Promoted version {latest.version} to production (accuracy={accuracy})")
else:
    print(f"Not promoted: accuracy {accuracy} < 0.95")
    exit(1)  # CI を失敗させる
```

---

## 9. モニタリング・アラート

### ヘルスチェックエンドポイント

```bash
# MLflow の組み込みヘルスチェック
curl http://mlflow-server:5000/health
# → "OK"

curl http://mlflow-server:5000/version
# → "2.x.x"
```

### Prometheus メトリクス

MLflow は組み込みで Prometheus メトリクスを公開しています：

```bash
curl http://mlflow-server:5000/metrics
# → WSGI リクエスト数、レイテンシ、エラー数 等
```

```yaml
# prometheus.yml
scrape_configs:
  - job_name: mlflow
    static_configs:
      - targets: ["mlflow-server:5000"]
    metrics_path: /metrics
```

### 監視すべき項目

| 指標 | 説明 | 閾値目安 |
| ---- | ---- | -------- |
| DB コネクション数 | pool 枯渇の検知 | max_connections の 80% |
| S3 PUT/GET レイテンシ | 大きなモデルのアップロード | P99 > 30s で警告 |
| API エラー率 | 5xx レスポンス | > 1% で警告 |
| メモリ使用量 | モデルロード時にスパイク | RSS > 4GB で警告 |
| DB ストレージ | Run 数増加に伴う増加 | 残量 20% 以下で警告 |

---

## 10. コスト最適化

### S3 ライフサイクルポリシー

```json
{
  "Rules": [
    {
      "Id": "move-old-experiments-to-glacier",
      "Status": "Enabled",
      "Filter": { "Prefix": "artifacts/" },
      "Transitions": [
        {
          "Days": 90,
          "StorageClass": "INTELLIGENT_TIERING"
        },
        {
          "Days": 365,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

### 不要な Run の定期削除

```python
# scripts/cleanup_runs.py
import mlflow
from datetime import datetime, timedelta

client = mlflow.MlflowClient()

# 90 日以上前の FAILED Run を削除
cutoff = int((datetime.now() - timedelta(days=90)).timestamp() * 1000)

runs = client.search_runs(
    experiment_ids=["1"],
    filter_string=f"attributes.status = 'FAILED' AND attributes.start_time < {cutoff}",
    max_results=1000,
)

for run in runs:
    client.delete_run(run.info.run_id)
    print(f"Deleted run {run.info.run_id}")
```

### PostgreSQL テーブルのメンテナンス

```sql
-- 定期的な VACUUM ANALYZE（Run 削除後に実行）
VACUUM ANALYZE runs;
VACUUM ANALYZE metrics;
VACUUM ANALYZE params;
VACUUM ANALYZE tags;

-- インデックスの確認
SELECT schemaname, tablename, indexname, idx_scan
FROM pg_stat_user_indexes
ORDER BY idx_scan ASC;
```

---

## 11. バックアップ・リストア

### PostgreSQL バックアップ

```bash
# フルバックアップ（cron で定期実行）
pg_dump \
  -h rds-host \
  -U mlflow \
  -d mlflow \
  -F c \
  -f /backup/mlflow_$(date +%Y%m%d).dump

# RDS の場合は自動バックアップ + スナップショットを使う
```

### S3 バックアップ

```bash
# バージョニング有効なら自動バックアップ済み
# 別リージョンにクロスリージョンレプリケーションを設定するのが安全
aws s3api put-bucket-replication \
  --bucket my-mlflow-bucket \
  --replication-configuration file://replication.json
```

### リストア手順

```bash
# 1. PostgreSQL をリストア
pg_restore -h rds-host -U mlflow -d mlflow_restore /backup/mlflow_20240101.dump

# 2. 接続文字列を新 DB に向ける
export MLFLOW_BACKEND_STORE_URI=postgresql://mlflow:pass@rds-host/mlflow_restore

# 3. Alembic でスキーマを最新化
mlflow db upgrade $MLFLOW_BACKEND_STORE_URI

# 4. S3 は変更不要（アーティファクトは S3 にそのまま残っている）
```

---

## 12. よくあるトラブルと対処

### Q: `sqlalchemy.exc.OperationalError: too many connections`

```bash
# 原因: Gunicorn ワーカー数 × コネクション数 > PostgreSQL max_connections
# 対処 1: PgBouncer（コネクションプーラー）を挟む
# 対処 2: pool_size を下げる
--backend-store-uri "postgresql://...?pool_size=3&max_overflow=5"
# 対処 3: PostgreSQL の max_connections を増やす
```

### Q: S3 アップロードが途中で失敗する（大きなモデルファイル）

```bash
# 原因: タイムアウトまたはマルチパートアップロードの失敗
# 対処: 環境変数でチャンクサイズ・タイムアウトを調整
export MLFLOW_S3_UPLOAD_EXTRA_ARGS='{"ServerSideEncryption": "aws:kms"}'
export AWS_DEFAULT_REGION=ap-northeast-1

# 不完全なマルチパートアップロードのクリーンアップ
aws s3api list-multipart-uploads --bucket my-mlflow-bucket
aws s3api abort-multipart-upload --bucket my-mlflow-bucket \
  --key KEY --upload-id UPLOAD_ID
```

### Q: UI が遅い（Run 数が多い）

```bash
# 原因: search_runs のクエリが遅い
# 対処 1: インデックスを確認
-- metrics テーブルに複合インデックス追加
CREATE INDEX CONCURRENTLY idx_metrics_run_key
ON metrics (run_uuid, key);

-- latest_metrics を活用（MLflow は自動で使う）
# 対処 2: 実験を分割して Run 数を減らす
```

### Q: `mlflow.register_model()` で `WAITING_FOR_REGISTRY` が続く

```bash
# 原因: S3 へのアップロードが完了していない
# 対処: await_creation_for を伸ばす
mlflow.register_model(
    model_uri,
    "my-model",
    await_creation_for=600,  # 10 分待つ（デフォルト 300 秒）
)
```

---

## 設定チェックリスト

本番移行前に確認すべき項目です：

```
インフラ
□ PostgreSQL Multi-AZ 有効
□ S3 バージョニング有効
□ S3 ライフサイクルポリシー設定
□ IAM ロール・ポリシー最小権限

ネットワーク
□ MLflow Server は VPC 内（Public IP 不要）
□ ALB / Nginx で TLS 終端
□ セキュリティグループで 5000 ポートを制限

認証
□ 認証が必要な場合は basic-auth または Nginx 認証を設定
□ デフォルトパスワードを変更
□ 管理者アカウントの MFA 設定

可用性
□ Gunicorn マルチワーカー設定
□ ヘルスチェック設定
□ リスタートポリシー（restart: unless-stopped）

監視
□ CloudWatch / Prometheus でメトリクス収集
□ エラーアラート設定
□ DB ストレージアラート設定

バックアップ
□ PostgreSQL 自動バックアップ有効（RDS）
□ S3 クロスリージョンレプリケーション
□ リストア手順の動作確認
```

---

## 関連ドキュメント

- [overview_for_nodejs_dev.md](overview_for_nodejs_dev.md) — MLflow 全体概要
- [store_sqlalchemy.md](store_sqlalchemy.md) — PostgreSQL の内部テーブル設計
- [artifacts.md](artifacts.md) — S3/GCS アーティファクトストアの実装詳細
- [server.md](server.md) — Flask + FastAPI サーバーの内部構造
