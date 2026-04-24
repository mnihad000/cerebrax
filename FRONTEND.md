# Cerebrax Frontend

## Purpose

The frontend is a planning workstation, not a static dashboard. It handles study intake, 3D exploration, scenario editing, simulation progress, and results comparison.

## App Structure (Next.js)

Recommended high-level structure:

- `apps/web/app/upload`: study upload and validation surface
- `apps/web/app/studies/[studyId]`: primary anatomy viewer
- `apps/web/app/studies/[studyId]/plan`: resection planning workspace
- `apps/web/app/studies/[studyId]/results/[scenarioId]`: result and explanation view
- `apps/web/components/viewer`: Three.js scene and overlays
- `apps/web/lib/api`: REST/WS client helpers and typed contracts
- `apps/web/state`: global client state stores

## Viewer and Interaction Model

Three.js responsibilities:

- render segmented anatomy meshes with clipping/visibility controls
- render lesion/resection regions with selection affordances
- render deformation/stress overlays as scalar and vector views
- support scenario overlays for A/B comparisons

Why Three.js:

- low-level control over mesh and shader behavior
- consistent browser performance for interactive geometry scenes
- support for medically oriented overlays and custom color maps

## State Management

Recommended pattern:

- Zustand for shared UI session state (active study, scenario params, selected layers)
- React query/fetch cache for server-backed entities (study status, job status, result payloads)
- derived selectors for visualization toggles and legend scales

Critical state slices:

- upload status + study metadata
- current resection parameters
- active job tracking (`job_id`, stage, progress)
- active result package and comparison baseline

## Route-Level UX Responsibilities

- upload route: file intake, validation status, metadata preview
- study route: scene exploration, layer toggles, basic annotations
- planner route: region/coordinate/volume controls and scenario submission
- result route: field overlays, risk panels, explanation blocks, scenario compare

## WebSocket Flow

1. frontend submits operation via REST (`POST /studies/{id}/segment`, `POST /simulations/run`)
2. backend returns `job_id`
3. frontend subscribes to `GET /ws/jobs/{job_id}`
4. progress events update UI timeline and progress bars
5. terminal event (`succeeded`/`failed`) triggers result fetch
6. result route loads `GET /studies/{study_id}/results/{scenario_id}`

Suggested WS message shape:

```json
{
  "job_id": "job_8f2f",
  "stage": "simulation",
  "status": "running",
  "progress": 62,
  "message": "Solving displacement field"
}
```

## Frontend Failure Handling

- stale/closed websocket: retry with backoff, fall back to status polling
- terminal failure: expose actionable error message and retry action
- partially available outputs: display completed sections and mark pending/failed parts clearly
