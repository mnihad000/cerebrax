# Cerebrax Database and Storage Schema

## Overview

Cerebrax stores relational metadata in PostgreSQL and large binary artifacts in object storage. The database references artifact paths/URLs rather than storing heavy data blobs inline.

## Entity Relationships

```mermaid
erDiagram
  USERS ||--o{ STUDIES : owns
  STUDIES ||--o{ SEGMENTATIONS : has
  STUDIES ||--o{ MESHES : has
  STUDIES ||--o{ SIMULATION_JOBS : runs
  SIMULATION_JOBS ||--o{ SIMULATION_OUTPUTS : produces
  SIMULATION_JOBS ||--o{ RISK_PREDICTIONS : yields
  SIMULATION_JOBS ||--o{ REPORTS : explains
```

## PostgreSQL Tables

### `users`

- `id` (uuid, pk)
- `email` (text, unique)
- `role` (text)
- `created_at` (timestamptz)

### `studies`

- `id` (text, pk)
- `user_id` (uuid, fk -> users.id)
- `modality` (text)
- `patient_age` (int)
- `status` (text)
- `volume_path` (text)
- `affine_json` (jsonb)
- `spacing_json` (jsonb)
- `created_at` (timestamptz)

### `segmentations`

- `id` (text, pk)
- `study_id` (text, fk -> studies.id)
- `model_name` (text)
- `model_version` (text)
- `mask_path` (text)
- `label_map_json` (jsonb)
- `confidence_json` (jsonb)
- `created_at` (timestamptz)

### `meshes`

- `id` (text, pk)
- `study_id` (text, fk -> studies.id)
- `segmentation_id` (text, fk -> segmentations.id)
- `mesh_path` (text)
- `format` (text)
- `vertex_count` (int)
- `face_count` (int)
- `created_at` (timestamptz)

### `simulation_jobs`

- `id` (text, pk)
- `study_id` (text, fk -> studies.id)
- `scenario_id` (text)
- `region` (text)
- `coordinates_json` (jsonb)
- `volume_cc` (numeric)
- `simulation_mode` (text)
- `status` (text)
- `error_message` (text, nullable)
- `created_at` (timestamptz)
- `completed_at` (timestamptz, nullable)

### `simulation_outputs`

- `id` (text, pk)
- `simulation_job_id` (text, fk -> simulation_jobs.id)
- `field_path` (text)
- `summary_json` (jsonb)
- `max_displacement` (numeric)
- `max_strain` (numeric)
- `created_at` (timestamptz)

### `risk_predictions`

- `id` (text, pk)
- `simulation_job_id` (text, fk -> simulation_jobs.id)
- `motor_risk` (numeric)
- `language_risk` (numeric)
- `cognitive_risk` (numeric)
- `uncertainty_json` (jsonb)
- `recovery_class` (text)
- `created_at` (timestamptz)

### `reports`

- `id` (text, pk)
- `simulation_job_id` (text, fk -> simulation_jobs.id)
- `audience` (text)
- `summary_text` (text)
- `caveats_json` (jsonb)
- `created_at` (timestamptz)

## Object Storage Layout

Bucket example: `cerebrax-dev`

Recommended key layout:

- `studies/{study_id}/raw/{filename}`
- `studies/{study_id}/normalized/volume.nii.gz`
- `studies/{study_id}/segmentations/{segmentation_id}/mask.nii.gz`
- `studies/{study_id}/meshes/{mesh_id}/brain_mesh.ply`
- `simulations/{job_id}/fields/displacement.npz`
- `simulations/{job_id}/fields/strain.npz`
- `reports/{report_id}/summary.json`

## Study/Job/Result Lifecycle Mapping

- study creation writes `studies` row and raw/normalized artifacts
- segmentation writes `segmentations` row and mask artifacts
- geometry writes `meshes` row and mesh artifacts
- simulation writes `simulation_jobs` + `simulation_outputs`
- prediction writes `risk_predictions`
- interpretation writes `reports`

This chain provides full lineage from source study to scenario-specific outputs.
