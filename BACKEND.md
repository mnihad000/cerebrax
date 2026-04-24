# Cerebrax Backend

## Backend Goals

- provide stable API contracts for frontend and automation
- orchestrate long-running jobs without blocking request threads
- isolate heavy compute into independently scalable workers
- keep metadata/query access fast and consistent

## FastAPI Gateway

Gateway responsibilities:

- auth/session validation
- study creation and request validation (Pydantic schemas)
- job creation and orchestration commands
- websocket streaming for job progress
- result aggregation from database + object storage

Gateway should remain stateless beyond request/session context; job truth lives in Redis + PostgreSQL.

## Worker Model

Recommended worker services:

- ingest worker: DICOM/NIfTI validation, normalization, metadata extraction
- segmentation worker: MONAI/PyTorch inference, mask export, confidence summaries
- geometry worker: mask-to-mesh conversion, cleanup, format export
- simulation worker: virtual resection, FEM/surrogate execution, field generation
- prediction worker: risk feature extraction and scoring
- interpretation worker: structured explanation/report generation

Each worker:

- consumes typed payloads from queue
- publishes progress events
- writes artifacts to object storage
- writes metadata/status rows to PostgreSQL

## Queue and Event Design

Redis roles:

- queue transport for async jobs
- pub/sub fanout for websocket progress updates

Core topics/channels:

- `jobs.segment`
- `jobs.geometry`
- `jobs.simulation`
- `jobs.predict`
- `jobs.interpret`
- `job_progress.{job_id}`

## Storage Responsibilities

- PostgreSQL stores durable metadata, relationships, statuses, summary metrics
- object storage stores large artifacts (volumes, masks, meshes, field files, reports)
- backend returns signed URLs or brokered downloads for protected assets

## Auth and Access Pattern

- bearer token auth for API operations
- per-user study ownership checks
- role-aware access for admin/research views
- signed URL TTLs for artifact access

## Orchestration Lifecycle

1. client submits operation
2. gateway validates and inserts job row as `queued`
3. gateway enqueues message with IDs + parameters
4. worker sets `running`, emits progress, writes outputs
5. worker sets `succeeded` or `failed` with diagnostics
6. gateway serves terminal status and result references

## Failure and Retry Strategy

- retries only for transient failures (network, temporary dependency outage)
- non-retryable failures are terminal with explicit error code + message
- orphan recovery scans queued/running jobs for timeout handling
- idempotency keys avoid duplicate scenario execution from client retries
