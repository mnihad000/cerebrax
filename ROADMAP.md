# Cerebrax Roadmap

## Hackathon MVP

## Phase 1: Foundation

- establish repo scaffolding and service contracts
- implement study upload and validation
- run one pretrained segmentation path
- render one anatomical mesh in browser

## Phase 2: Interactive Viewer

- add region selection and clipping controls
- add scenario creation panel
- enable layer toggles for anatomy and lesions

## Phase 3: Simulation Engine

- integrate initial FEA or surrogate execution path
- stream simulation progress to UI
- show displacement and scalar overlays

## Phase 4: Risk Layer

- add first-pass risk scoring outputs
- add caveat and confidence messaging
- support scenario comparison in results panel

## Post-Hackathon Milestones

- atlas-aware feature extraction and region analysis
- improved material modeling and uncertainty quantification
- stronger validation datasets and benchmarking
- configurable report generation and export formats
- role-based collaboration and auditability features

## Stretch Goals

- tractography-aware risk estimation
- longitudinal recovery forecasting
- scenario ranking/optimization assistant
- institution-specific model fine-tuning workflow

## Key Risks

- inconsistent imaging quality and metadata
- coordinate misalignment across UI/mesh/solver spaces
- real-time latency under full physics solve constraints
- over-interpretation of risk predictions without uncertainty context
- weak validation signal from demo-only datasets

## Validation Plan

Technical validation:

- segmentation quality metrics (Dice/IoU by structure)
- simulation consistency checks against baseline cases
- surrogate vs full-solve error tracking

Product validation:

- clinician/researcher usability sessions
- scenario-comparison usefulness scoring
- clarity scoring for explanation outputs

Governance validation:

- uncertainty and limitation statements shown in all reports
- explicit non-diagnostic positioning in UI and docs
