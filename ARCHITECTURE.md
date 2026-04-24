# Cerebrax Architecture

## System Overview

Cerebrax is a distributed planning system where the web client coordinates long-running imaging and simulation jobs through a FastAPI gateway and specialized workers.

Primary boundaries:

- client boundary: Next.js UI, upload flow, scenario planning, visualization
- control boundary: API gateway, auth/session, orchestration, websocket updates
- compute boundary: ingestion, segmentation, geometry, simulation, prediction, interpretation workers
- data boundary: PostgreSQL metadata + object storage artifacts

## Service Topology

```mermaid
flowchart LR
  UI[Next.js Client] -->|HTTPS + WS| API[FastAPI Gateway]
  API --> AUTH[Auth + Session]
  API --> ORCH[Job Orchestrator]
  ORCH --> Q[Redis Queue/PubSub]

  Q --> INGEST[Ingest Worker]
  Q --> SEG[Segmentation Worker]
  Q --> GEO[Geometry Worker]
  Q --> SIM[Simulation Worker]
  Q --> PRED[Prediction Worker]
  Q --> NLP[Interpretation Worker]

  INGEST --> OBJ[(Object Storage)]
  SEG --> OBJ
  GEO --> OBJ
  SIM --> OBJ
  PRED --> PG[(PostgreSQL)]
  NLP --> PG
  API --> PG
  API --> OBJ
```

## Job Orchestration Flow

Job state model:

- `queued`: accepted and persisted
- `running`: worker started execution
- `succeeded`: outputs published and indexed
- `failed`: terminal error + diagnostic message

```mermaid
sequenceDiagram
  participant U as User
  participant C as Client
  participant G as Gateway
  participant R as Redis
  participant W as Worker
  participant D as Data Stores

  U->>C: Submit operation (segment/simulate)
  C->>G: POST request
  G->>D: Persist job record (queued)
  G->>R: Publish job payload
  G-->>C: Return job_id
  C->>G: Subscribe WS /ws/jobs/{job_id}
  R->>W: Consume payload
  W->>D: Update running + write outputs
  W->>R: Publish progress events
  R->>G: Progress messages
  G-->>C: WS progress updates
  W->>D: Mark succeeded/failed
  G-->>C: Terminal status event
```

## Data Flow Guarantees

- artifact-first writes: heavy outputs are stored in object storage before result rows are finalized
- idempotent workers: repeated queue deliveries should not duplicate outputs
- version tagging: model/simulation version metadata travels with each job/result record
- scenario isolation: each resection scenario maps to a distinct simulation job and result package

## Deployment Boundary Rules

- frontend deploys independently from API/workers
- API nodes stay latency-oriented; compute-heavy tasks stay on worker nodes
- workers scale by queue depth and job duration, not API traffic
- websocket-capable gateway hosting is required for live progress UX
