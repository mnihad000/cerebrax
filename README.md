# Cerebrax

Physics-informed neurosurgical planning with AI, 3D reconstruction, and interactive what-if simulation.

## Problem

Neurosurgical planning is high-stakes and spatially complex. Small resection changes can alter motor, language, and cognitive outcomes, while current workflows rely heavily on static imaging plus manual interpretation.

## Solution

Cerebrax provides a decision-support workflow that starts from MRI/DICOM inputs and produces:

- 3D anatomical reconstructions
- virtual resection scenarios
- deformation and stress estimates
- functional risk summaries
- explainable scenario comparisons

The goal is preoperative insight, not autonomous decision making.

## Core Features

- MRI/DICOM upload, validation, and normalization
- segmentation and 3D reconstruction pipeline
- interactive resection planning in browser
- biomechanics simulation (full FEA or surrogate mode)
- risk estimation across motor/language/cognitive domains
- AI-assisted explanation built from structured outputs

## Demo Flow

1. Upload a sample study.
2. Generate segmentation and view anatomy.
3. Define a virtual resection region.
4. Launch simulation and stream progress.
5. Visualize displacement/stress overlays.
6. Inspect predicted risk scores.
7. Generate a structured explanation.
8. Compare scenarios side by side.

## Stack Snapshot

- Frontend: Next.js, TypeScript, Three.js, WebSockets
- Backend: FastAPI, Pydantic, Redis queue/pub-sub, worker services
- ML: PyTorch, MONAI bundles, NiBabel, pydicom
- Simulation: FEniCSx-oriented FEM flow, Gmsh/PyVista tooling
- Data: PostgreSQL + S3-compatible object storage
- Infra: Docker, GitHub Actions CI/CD, Vercel + container/VM workers

## Quickstart

1. Install Node.js 18+ and Python 3.11+.
2. Start infrastructure: Postgres + Redis (Docker recommended).
3. Start API gateway and workers.
4. Start the Next.js frontend.
5. Run upload -> segment -> simulate -> review result flow.

Detailed setup and environment variables are in [DEPLOYMENT.md](DEPLOYMENT.md).

## Deep Docs

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [FRONTEND.md](FRONTEND.md)
- [BACKEND.md](BACKEND.md)
- [ML_PIPELINE.md](ML_PIPELINE.md)
- [SIMULATION.md](SIMULATION.md)
- [API_SPEC.md](API_SPEC.md)
- [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)
- [DEPLOYMENT.md](DEPLOYMENT.md)
- [ROADMAP.md](ROADMAP.md)

## Disclaimer

Cerebrax is a research prototype for simulation and planning support. It is not a medical device and not approved for diagnosis or treatment decisions.
