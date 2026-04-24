# Cerebrax API Specification

## Conventions

- base URL example: `http://localhost:8000`
- auth: bearer token for protected routes
- content type: `application/json` unless upload endpoint specifies multipart
- async operations return `job_id` and are tracked via status endpoint and websocket channel

## `POST /studies/upload`

Create a study from uploaded imaging data and metadata.

Request example (`multipart/form-data` + JSON metadata field):

```json
{
  "modality": "MRI",
  "patient_age": 47,
  "tags": ["demo", "left-temporal"]
}
```

Response example:

```json
{
  "study_id": "study_cerebrax_123",
  "status": "uploaded",
  "metadata": {
    "modality": "MRI",
    "patient_age": 47
  }
}
```

## `POST /studies/{study_id}/segment`

Queue segmentation for an existing study.

Request example:

```json
{
  "model_name": "brain_segmentation_bundle",
  "model_version": "2026.04.1"
}
```

Response example:

```json
{
  "job_id": "job_seg_001",
  "status": "queued",
  "stage": "segmentation"
}
```

## `GET /studies/{study_id}/mesh`

Return mesh metadata and artifact URLs.

Response example:

```json
{
  "study_id": "study_cerebrax_123",
  "meshes": [
    {
      "mesh_id": "mesh_001",
      "format": "ply",
      "vertex_count": 218332,
      "face_count": 436110,
      "signed_url": "https://storage.example/mesh_001.ply?signature=..."
    }
  ]
}
```

## `POST /simulations/run`

Queue a virtual resection simulation.

Request example:

```json
{
  "study_id": "study_cerebrax_123",
  "scenario_id": "scenario_A",
  "region": "left_temporal",
  "coordinates": [32.1, -18.3, 44.7],
  "volume_cc": 12.5,
  "age": 47,
  "simulation_mode": "surrogate"
}
```

Response example:

```json
{
  "job_id": "job_sim_042",
  "status": "queued",
  "stage": "simulation"
}
```

## `GET /simulations/{job_id}`

Fetch simulation job status and, when complete, outputs.

Response example (`running`):

```json
{
  "job_id": "job_sim_042",
  "status": "running",
  "progress": 58,
  "stage": "solve",
  "message": "Computing displacement field"
}
```

Response example (`succeeded`):

```json
{
  "job_id": "job_sim_042",
  "status": "succeeded",
  "scenario_id": "scenario_A",
  "outputs": {
    "max_displacement": 2.3,
    "max_strain": 0.19,
    "field_path": "s3://cerebrax-dev/simulations/job_sim_042/fields.npz"
  }
}
```

## `GET /ws/jobs/{job_id}`

WebSocket stream for real-time job updates.

Message example:

```json
{
  "job_id": "job_sim_042",
  "status": "running",
  "stage": "postprocess",
  "progress": 82,
  "message": "Summarizing regional metrics"
}
```

Terminal message example:

```json
{
  "job_id": "job_sim_042",
  "status": "succeeded",
  "progress": 100
}
```

## `GET /studies/{study_id}/results/{scenario_id}`

Return structured result package for UI rendering and explanation.

Response example:

```json
{
  "study_id": "study_cerebrax_123",
  "scenario_id": "scenario_A",
  "simulation": {
    "max_displacement": 2.3,
    "max_strain": 0.19
  },
  "risk": {
    "motor_risk": 0.28,
    "language_risk": 0.41,
    "cognitive_risk": 0.34,
    "recovery_class": "moderate"
  },
  "artifacts": {
    "mesh_url": "https://storage.example/mesh_001.ply?signature=...",
    "field_url": "https://storage.example/fields_job_sim_042.npz?signature=..."
  }
}
```

## `POST /interpret`

Generate human-readable interpretation from structured output fields.

Request example:

```json
{
  "study_id": "study_cerebrax_123",
  "scenario_id": "scenario_A",
  "result_summary": {
    "region": "left_temporal",
    "volume_cc": 12.5,
    "max_displacement": 2.3,
    "risk": {
      "motor_risk": 0.28,
      "language_risk": 0.41,
      "cognitive_risk": 0.34
    }
  },
  "audience": "clinician"
}
```

Response example:

```json
{
  "report_id": "report_118",
  "summary": "Scenario A shows moderate predicted language risk with lower motor impact compared with baseline.",
  "caveats": [
    "Prediction uncertainty increases near atlas boundary regions.",
    "Results are simulation-derived and should be interpreted with clinical context."
  ]
}
```

## Error Model

Common error shape:

```json
{
  "error_code": "INVALID_REQUEST",
  "message": "volume_cc must be greater than 0",
  "details": {
    "field": "volume_cc"
  }
}
```
