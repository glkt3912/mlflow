# MLflow × FastAPI 実践レシピ — NestJS 開発者向け

> NestJS の代わりに FastAPI で ML API を作るとき、
> MLflow とどう組み合わせるかを実践的なコードで示します。
> 「NestJS でこう書くやつ」という対応を常に意識します。

---

## FastAPI と NestJS の対応関係

```
NestJS                    FastAPI
──────────────────────    ──────────────────────
@Controller('/users')  →  @router.get('/users')
@Injectable()          →  Depends() / lifespan
@Module()              →  router + app.include_router()
DTO (class-validator)  →  Pydantic BaseModel
@Get() / @Post()       →  @router.get() / @router.post()
Middleware             →  Middleware / Depends
Guards                 →  Depends (認証)
Pipes                  →  Pydantic バリデーション
app.listen(3000)       →  uvicorn.run(app, port=8000)
```

---

## プロジェクト構成

```
ml-api/
├── main.py              ← NestJS の main.ts
├── app/
│   ├── __init__.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── experiments.py   ← NestJS の ExperimentsController
│   │   └── models.py        ← NestJS の ModelsController
│   ├── services/
│   │   ├── __init__.py
│   │   ├── tracking.py      ← NestJS の TrackingService
│   │   └── registry.py      ← NestJS の RegistryService
│   └── schemas/
│       ├── __init__.py
│       └── run.py           ← NestJS の DTO
├── pyproject.toml       ← package.json
└── requirements.txt     ← package-lock.json の依存定義
```

---

## 基本セットアップ

### インストール

```bash
# uv（推奨、npm に相当）
uv add fastapi uvicorn mlflow pydantic

# pip（npm install に相当）
pip install fastapi uvicorn mlflow pydantic
```

### `main.py` — アプリ起動

```python
# main.py（NestJS の main.ts に相当）
from contextlib import asynccontextmanager
import mlflow
from fastapi import FastAPI
from app.routers import experiments, models

# アプリ起動・停止時の処理（NestJS の onModuleInit/onModuleDestroy）
@asynccontextmanager
async def lifespan(app: FastAPI):
    # 起動時
    mlflow.set_tracking_uri("http://localhost:5000")
    print("MLflow Tracking URI set")
    yield
    # 停止時（クリーンアップ）
    print("Shutting down")

app = FastAPI(title="ML API", lifespan=lifespan)

# ルーター登録（NestJS の AppModule imports に相当）
app.include_router(experiments.router, prefix="/experiments", tags=["experiments"])
app.include_router(models.router, prefix="/models", tags=["models"])

# 起動
# uvicorn main:app --reload --port 8000
```

---

## Pydantic DTO（NestJS の class-validator と同じ）

```python
# app/schemas/run.py
from pydantic import BaseModel, Field
from typing import Optional

# NestJS の CreateRunDto に相当
class CreateRunRequest(BaseModel):
    experiment_name: str = Field(..., description="実験名")
    run_name: Optional[str] = Field(None, description="Run 名")
    params: dict[str, str] = Field(default_factory=dict)
    tags: dict[str, str] = Field(default_factory=dict)

class LogMetricRequest(BaseModel):
    run_id: str
    key: str
    value: float
    step: int = 0

class RunResponse(BaseModel):
    run_id: str
    experiment_id: str
    status: str
    start_time: int
    params: dict[str, str]
    metrics: dict[str, float]

    # NestJS の @Expose() + ClassSerializerInterceptor に相当
    class Config:
        from_attributes = True  # ORM オブジェクトから変換可能にする
```

```typescript
// NestJS での同等 DTO
import { IsString, IsOptional, IsNumber } from "class-validator";

export class CreateRunRequest {
  @IsString()
  experimentName: string;

  @IsOptional()
  @IsString()
  runName?: string;

  params: Record<string, string> = {};
}
```

---

## Service 層 — MLflow の操作をカプセル化

```python
# app/services/tracking.py（NestJS の TrackingService に相当）
import mlflow
from mlflow import MlflowClient
from app.schemas.run import RunResponse

class TrackingService:
    """MLflow Tracking の操作をカプセル化するサービス"""

    def __init__(self):
        self.client = MlflowClient()

    def get_or_create_experiment(self, name: str) -> str:
        """実験を取得または作成して experiment_id を返す"""
        experiment = self.client.get_experiment_by_name(name)
        if experiment is None:
            return self.client.create_experiment(name)
        return experiment.experiment_id

    def create_run(
        self,
        experiment_name: str,
        run_name: str | None = None,
        params: dict[str, str] | None = None,
        tags: dict[str, str] | None = None,
    ) -> str:
        """Run を作成してパラメーターとタグを記録し、run_id を返す"""
        experiment_id = self.get_or_create_experiment(experiment_name)

        with mlflow.start_run(
            experiment_id=experiment_id,
            run_name=run_name,
        ) as run:
            if params:
                mlflow.log_params(params)
            if tags:
                mlflow.set_tags(tags)
            return run.info.run_id

    def log_metrics(
        self,
        run_id: str,
        metrics: dict[str, float],
        step: int = 0,
    ) -> None:
        """メトリクスを記録する"""
        self.client.log_batch(
            run_id=run_id,
            metrics=[
                mlflow.entities.Metric(key=k, value=v,
                                       timestamp=0, step=step)
                for k, v in metrics.items()
            ],
        )

    def get_run(self, run_id: str) -> RunResponse:
        """Run 情報を取得する"""
        run = self.client.get_run(run_id)
        return RunResponse(
            run_id=run.info.run_id,
            experiment_id=run.info.experiment_id,
            status=run.info.status,
            start_time=run.info.start_time,
            params=run.data.params,
            metrics=run.data.metrics,
        )

    def finish_run(self, run_id: str, status: str = "FINISHED") -> None:
        """Run を終了する"""
        self.client.set_terminated(run_id, status)

    def search_runs(
        self,
        experiment_name: str,
        filter_string: str = "",
        max_results: int = 10,
    ) -> list[RunResponse]:
        """Run を検索する"""
        experiment_id = self.get_or_create_experiment(experiment_name)
        runs = self.client.search_runs(
            experiment_ids=[experiment_id],
            filter_string=filter_string,
            max_results=max_results,
            order_by=["start_time DESC"],
        )
        return [
            RunResponse(
                run_id=r.info.run_id,
                experiment_id=r.info.experiment_id,
                status=r.info.status,
                start_time=r.info.start_time,
                params=r.data.params,
                metrics=r.data.metrics,
            )
            for r in runs
        ]
```

---

## DI（依存性注入）— NestJS の `@Injectable()` に相当

FastAPI の DI は `Depends()` を使います。NestJS より明示的です。

```python
# app/dependencies.py
from functools import lru_cache
from app.services.tracking import TrackingService
from app.services.registry import RegistryService

# lru_cache でシングルトン（NestJS の @Injectable() scope: Scope.DEFAULT）
@lru_cache(maxsize=1)
def get_tracking_service() -> TrackingService:
    return TrackingService()

@lru_cache(maxsize=1)
def get_registry_service() -> RegistryService:
    return RegistryService()
```

---

## Controller（Router）— `@Controller()` に相当

```python
# app/routers/experiments.py
from fastapi import APIRouter, Depends, HTTPException, status
from app.schemas.run import CreateRunRequest, LogMetricRequest, RunResponse
from app.services.tracking import TrackingService
from app.dependencies import get_tracking_service

router = APIRouter()  # NestJS の @Controller() に相当

# NestJS の @Post() + @Body() に相当
@router.post("/runs", response_model=dict, status_code=status.HTTP_201_CREATED)
async def create_run(
    body: CreateRunRequest,
    service: TrackingService = Depends(get_tracking_service),  # ← DI
):
    """新しい Run を作成する"""
    run_id = service.create_run(
        experiment_name=body.experiment_name,
        run_name=body.run_name,
        params=body.params,
        tags=body.tags,
    )
    return {"run_id": run_id}

# NestJS の @Get(':id') に相当
@router.get("/runs/{run_id}", response_model=RunResponse)
async def get_run(
    run_id: str,  # ← パスパラメーター（NestJS の @Param('id')）
    service: TrackingService = Depends(get_tracking_service),
):
    """Run 情報を取得する"""
    try:
        return service.get_run(run_id)
    except Exception as e:
        raise HTTPException(status_code=404, detail=str(e))

# NestJS の @Post(':id/metrics') に相当
@router.post("/runs/{run_id}/metrics", status_code=status.HTTP_204_NO_CONTENT)
async def log_metrics(
    run_id: str,
    body: LogMetricRequest,
    service: TrackingService = Depends(get_tracking_service),
):
    """メトリクスを記録する"""
    service.log_metrics(run_id, body.metrics, body.step)

# NestJS の @Get() + @Query() に相当
@router.get("", response_model=list[RunResponse])
async def search_runs(
    experiment_name: str,          # クエリパラメーター
    filter_string: str = "",       # オプショナルクエリ
    max_results: int = 10,
    service: TrackingService = Depends(get_tracking_service),
):
    """Run を検索する"""
    return service.search_runs(experiment_name, filter_string, max_results)
```

---

## Model Registry API

```python
# app/services/registry.py
import mlflow
from mlflow import MlflowClient

class RegistryService:

    def __init__(self):
        self.client = MlflowClient()

    def register_model(self, run_id: str, model_name: str) -> int:
        """Run からモデルを Registry に登録してバージョン番号を返す"""
        model_uri = f"runs:/{run_id}/model"
        result = mlflow.register_model(model_uri, model_name)
        return result.version

    def set_alias(self, model_name: str, alias: str, version: int) -> None:
        """バージョンに別名（alias）を設定する"""
        self.client.set_registered_model_alias(model_name, alias, version)

    def get_model_uri(self, model_name: str, alias: str) -> str:
        """alias からモデル URI を取得する"""
        return f"models:/{model_name}@{alias}"

    def load_model(self, model_name: str, alias: str):
        """alias でモデルをロードする"""
        uri = self.get_model_uri(model_name, alias)
        return mlflow.pyfunc.load_model(uri)

    def list_versions(self, model_name: str) -> list[dict]:
        """モデルのバージョン一覧を返す"""
        versions = self.client.search_model_versions(f"name='{model_name}'")
        return [
            {
                "version": v.version,
                "status": v.status,
                "run_id": v.run_id,
                "aliases": v.aliases,
            }
            for v in versions
        ]
```

```python
# app/routers/models.py
from fastapi import APIRouter, Depends
from pydantic import BaseModel
from app.services.registry import RegistryService
from app.dependencies import get_registry_service

router = APIRouter()

class RegisterModelRequest(BaseModel):
    run_id: str
    model_name: str

class SetAliasRequest(BaseModel):
    alias: str
    version: int

class PredictRequest(BaseModel):
    inputs: list  # モデルの入力データ

@router.post("/{model_name}/versions")
async def register_model(
    model_name: str,
    body: RegisterModelRequest,
    service: RegistryService = Depends(get_registry_service),
):
    version = service.register_model(body.run_id, model_name)
    return {"version": version}

@router.put("/{model_name}/aliases")
async def set_alias(
    model_name: str,
    body: SetAliasRequest,
    service: RegistryService = Depends(get_registry_service),
):
    service.set_alias(model_name, body.alias, body.version)
    return {"ok": True}

@router.get("/{model_name}/versions")
async def list_versions(
    model_name: str,
    service: RegistryService = Depends(get_registry_service),
):
    return service.list_versions(model_name)

@router.post("/{model_name}/predict")
async def predict(
    model_name: str,
    alias: str,  # クエリパラメーター: ?alias=production
    body: PredictRequest,
    service: RegistryService = Depends(get_registry_service),
):
    """推論エンドポイント"""
    model = service.load_model(model_name, alias)
    result = model.predict(body.inputs)
    return {"predictions": result.tolist()}
```

---

## Middleware — NestJS の Middleware に相当

```python
# app/middleware.py
import time
import logging
from fastapi import Request

logger = logging.getLogger(__name__)

# NestJS の NestMiddleware.use() に相当
async def logging_middleware(request: Request, call_next):
    start = time.time()
    response = await call_next(request)
    duration = time.time() - start
    logger.info(
        f"{request.method} {request.url.path} "
        f"→ {response.status_code} ({duration:.3f}s)"
    )
    return response

# main.py に追加
# from starlette.middleware.base import BaseHTTPMiddleware
# app.add_middleware(BaseHTTPMiddleware, dispatch=logging_middleware)
```

---

## 認証 Guard — NestJS の AuthGuard に相当

```python
# app/auth.py
from fastapi import Depends, HTTPException, Security, status
from fastapi.security import APIKeyHeader

api_key_header = APIKeyHeader(name="X-API-Key")

# NestJS の @UseGuards(AuthGuard) に相当
async def require_api_key(api_key: str = Security(api_key_header)):
    if api_key != "secret-key":  # 実際は環境変数から
        raise HTTPException(
            status_code=status.HTTP_403_FORBIDDEN,
            detail="Invalid API key",
        )
    return api_key

# ルーターに適用
@router.post("/runs", dependencies=[Depends(require_api_key)])
async def create_run(...):
    ...
```

---

## バックグラウンドタスク — NestJS の Queue/Bull に相当

MLflow の学習ジョブは時間がかかる。HTTP リクエストをブロックせずに非同期実行します。

```python
# app/routers/training.py
from fastapi import APIRouter, BackgroundTasks
from pydantic import BaseModel
import mlflow
from sklearn.linear_model import Ridge
import numpy as np

router = APIRouter()

class TrainRequest(BaseModel):
    experiment_name: str
    alpha: float = 1.0
    n_samples: int = 1000

def run_training(experiment_name: str, alpha: float, n_samples: int):
    """バックグラウンドで実行される学習タスク"""
    mlflow.set_experiment(experiment_name)

    with mlflow.start_run():
        mlflow.log_param("alpha", alpha)
        mlflow.log_param("n_samples", n_samples)

        # ダミーデータで学習
        X = np.random.randn(n_samples, 10)
        y = np.random.randn(n_samples)

        model = Ridge(alpha=alpha)
        model.fit(X, y)
        score = model.score(X, y)

        mlflow.log_metric("r2_score", score)
        mlflow.sklearn.log_model(model, "model")

# NestJS の @Post() + @Res({ passthrough: true }) で 202 Accepted に近い
@router.post("/train", status_code=202)
async def train(
    body: TrainRequest,
    background_tasks: BackgroundTasks,  # ← FastAPI の組み込み非同期タスク
):
    """学習を非同期で開始する"""
    background_tasks.add_task(
        run_training,
        body.experiment_name,
        body.alpha,
        body.n_samples,
    )
    return {"message": "Training started"}
```

---

## 推論 API の全体像

```python
# app/routers/inference.py — 本番推論エンドポイント
import mlflow.pyfunc
from fastapi import APIRouter, HTTPException
from pydantic import BaseModel
import pandas as pd

router = APIRouter()

# モデルのキャッシュ（シングルトン）
_model_cache: dict[str, mlflow.pyfunc.PyFuncModel] = {}

def get_model(model_name: str, alias: str = "production"):
    cache_key = f"{model_name}@{alias}"
    if cache_key not in _model_cache:
        try:
            _model_cache[cache_key] = mlflow.pyfunc.load_model(
                f"models:/{model_name}@{alias}"
            )
        except Exception as e:
            raise HTTPException(status_code=404,
                                detail=f"Model not found: {e}")
    return _model_cache[cache_key]

class PredictRequest(BaseModel):
    # DataFrame 形式（MLflow の標準入力形式）
    dataframe_records: list[dict]

class PredictResponse(BaseModel):
    predictions: list[float]
    model_name: str
    alias: str

@router.post("/{model_name}/predict", response_model=PredictResponse)
async def predict(
    model_name: str,
    alias: str = "production",
    body: PredictRequest,
):
    model = get_model(model_name, alias)
    df = pd.DataFrame(body.dataframe_records)
    predictions = model.predict(df)

    return PredictResponse(
        predictions=predictions.tolist(),
        model_name=model_name,
        alias=alias,
    )
```

---

## 環境変数管理 — NestJS の ConfigModule に相当

```python
# app/config.py
from pydantic_settings import BaseSettings  # pip install pydantic-settings

class Settings(BaseSettings):
    mlflow_tracking_uri: str = "http://localhost:5000"
    mlflow_registry_uri: str = "http://localhost:5000"
    api_key: str = "dev-key"
    model_cache_ttl: int = 300  # 秒

    class Config:
        env_file = ".env"  # NestJS の .env 読み込みと同じ

# シングルトン取得
from functools import lru_cache

@lru_cache
def get_settings() -> Settings:
    return Settings()

# 使用
@router.on_event("startup")
async def startup():
    settings = get_settings()
    mlflow.set_tracking_uri(settings.mlflow_tracking_uri)
```

```
# .env（NestJS と同じ形式）
MLFLOW_TRACKING_URI=http://mlflow-server:5000
API_KEY=production-secret-key
MODEL_CACHE_TTL=600
```

---

## テスト — NestJS の Jest + Supertest に相当

```python
# tests/test_experiments_router.py
import pytest
from fastapi.testclient import TestClient  # Supertest に相当
from unittest.mock import MagicMock, patch
from main import app
from app.dependencies import get_tracking_service
from app.services.tracking import TrackingService

# モックサービス（NestJS の jest.mock() に相当）
@pytest.fixture
def mock_tracking_service():
    service = MagicMock(spec=TrackingService)
    service.create_run.return_value = "test-run-id-123"
    return service

@pytest.fixture
def client(mock_tracking_service):
    # DI をモックで上書き（NestJS の overrideProvider に相当）
    app.dependency_overrides[get_tracking_service] = lambda: mock_tracking_service
    with TestClient(app) as client:
        yield client
    app.dependency_overrides.clear()

def test_create_run(client, mock_tracking_service):
    response = client.post(
        "/experiments/runs",
        json={
            "experiment_name": "test-experiment",
            "run_name": "test-run",
            "params": {"alpha": "0.5"},
        },
    )
    assert response.status_code == 201
    assert response.json()["run_id"] == "test-run-id-123"

    # サービスが正しく呼ばれたか確認（jest.expect().toHaveBeenCalledWith() に相当）
    mock_tracking_service.create_run.assert_called_once_with(
        experiment_name="test-experiment",
        run_name="test-run",
        params={"alpha": "0.5"},
        tags={},
    )
```

```bash
# テスト実行（jest と同じ感覚）
pytest tests/ -v
pytest tests/test_experiments_router.py::test_create_run -v
```

---

## Docker 構成

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app

# 依存インストール（npm ci に相当）
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# 起動（npm start に相当）
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]
```

```yaml
# docker-compose.yml
services:
  api:
    build: .
    ports:
      - "8000:8000"
    environment:
      - MLFLOW_TRACKING_URI=http://mlflow:5000
    depends_on:
      - mlflow

  mlflow:
    image: python:3.11-slim
    command: >
      bash -c "pip install mlflow &&
               mlflow server
               --backend-store-uri postgresql://user:pass@postgres/mlflow
               --default-artifact-root s3://my-bucket/mlflow
               --host 0.0.0.0
               --port 5000"
    ports:
      - "5000:5000"
    depends_on:
      - postgres

  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: mlflow
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
```

---

## まとめ：対応表

| NestJS | FastAPI + MLflow |
| ------ | --------------- |
| `@Controller('/path')` | `router = APIRouter()` + `app.include_router(router, prefix='/path')` |
| `@Get()` / `@Post()` | `@router.get()` / `@router.post()` |
| `@Body()` | 引数に `body: MySchema` を定義（Pydantic 自動バリデーション） |
| `@Param('id')` | パス定義 `/{id}` + 引数 `id: str` |
| `@Query('key')` | 引数 `key: str = Query(...)` |
| `@Injectable()` | `@lru_cache` でシングルトン + `Depends()` で注入 |
| `@Module({ imports })` | `app.include_router(router)` |
| `app.useGlobalPipes()` | Pydantic が自動で行う |
| `@UseGuards(AuthGuard)` | `Depends(require_api_key)` |
| `@UseInterceptors(X)` | `BaseHTTPMiddleware` |
| `ConfigModule.forRoot()` | `pydantic_settings.BaseSettings` |
| `TestingModule.overrideProvider()` | `app.dependency_overrides[dep] = mock` |
| `SuperTest` | `TestClient(app)` |
| `nest start --watch` | `uvicorn main:app --reload` |
