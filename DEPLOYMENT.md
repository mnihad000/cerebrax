# Cerebrax Deployment

## Local Development

## Prerequisites

- Node.js 18+
- Python 3.11 or 3.12
- Docker (recommended for local infra)

## Service Setup

Frontend:

```bash
cd apps/web
npm install
npm run dev
```

API gateway:

```bash
cd apps/api-gateway
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn main:app --reload
```

MONAI example dependency install:

```bash
pip install torch "monai[fire]" requests huggingface_hub nibabel pydicom
python -m monai.bundle download spleen_ct_segmentation --bundle_dir ./models/bundles
```

Redis + Postgres:

```bash
docker compose up -d postgres redis
```

## End-to-End Local Loop

1. start Postgres and Redis
2. start API gateway
3. start segmentation worker
4. start simulation worker
5. start frontend
6. execute upload -> segment -> simulate -> results flow

## Environment Variables

```env
# frontend
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000

# backend
APP_ENV=development
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/cerebrax
REDIS_URL=redis://localhost:6379/0
OBJECT_STORAGE_BUCKET=cerebrax-dev
OBJECT_STORAGE_ENDPOINT=http://localhost:9000
OBJECT_STORAGE_ACCESS_KEY=minio
OBJECT_STORAGE_SECRET_KEY=minio123

# model and services
SEGMENTATION_MODEL_PATH=./models/bundles/spleen_ct_segmentation
SIMULATION_MODE=surrogate
LLM_PROVIDER=gemini
GEMINI_API_KEY=your_key_here
```

## Cloud Topology

- frontend: Vercel-hosted Next.js app
- API gateway: container platform or VM (WebSocket-capable)
- workers: separate autoscaled deployment group
- PostgreSQL: managed service (Neon/Supabase/RDS-class)
- object storage: S3-compatible provider (S3/R2/MinIO-compatible)

## CI/CD

Recommended GitHub Actions flow:

1. lint and test frontend/backend
2. build frontend artifact
3. build API/worker container images
4. run migration checks
5. deploy frontend and backend stacks independently

## Placement Guidance

- keep frontend and API deploy pipelines independent
- keep API and workers logically separate even if same cloud account
- avoid colocating heavy simulation with latency-sensitive gateway processes

## Operational Notes

- WebSockets must be supported by the API host for live progress streaming
- queue depth and job duration should drive worker autoscaling
- keep long-running model/simulation jobs out of request-response lifecycle
