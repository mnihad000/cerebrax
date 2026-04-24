# Cerebrax Simulation Pipeline

## Objective

Estimate tissue deformation and stress redistribution after a proposed virtual resection, then provide structured outputs for visualization and risk modeling.

## FEA-Oriented Pipeline

1. receive anatomical geometry and resection definition
2. produce simulation-ready tetrahedral mesh
3. apply resection operation (removal/weakened region)
4. assign material parameters and boundary constraints
5. solve displacement field
6. derive strain/stress fields and regional metrics
7. publish artifacts and summaries

## Mesh Generation

Input geometry sources:

- segmentation-derived surfaces
- lesion/resection masks
- optional atlas constraints

Mesh generation steps:

- surface cleanup and watertight checks
- tetrahedralization (Gmsh pipeline)
- quality filtering (aspect ratio, element distortion)
- mapping between UI coordinates and solver coordinates

## Material Assumptions

MVP:

- homogeneous linear elastic tissue
- fixed baseline boundary conditions

Intermediate:

- region-aware parameter sets
- lesion-adjacent parameter adjustments

Advanced:

- nonlinear/viscoelastic behavior
- anisotropic or heterogeneous models

## Solver Strategy

Primary path:

- FEniCS/FEniCSx-style finite element formulation
- displacement solve with constraint handling
- scalar/vector field export for postprocessing

Performance modes:

- mode A: full physics solve for offline/high-fidelity runs
- mode B: learned surrogate for interactive what-if latency

## Surrogate Model Strategy

- generate supervised training pairs from full-solve runs
- condition on resection geometry, location, and tissue parameters
- predict displacement/strain proxies with calibrated uncertainty
- monitor surrogate drift against periodic full-solve baselines

## Output Package

Simulation outputs should include:

- displacement vectors
- strain/stress scalar summaries
- regional distortion metrics
- max-displacement/max-strain indicators
- solver mode and version metadata

## Failure Modes and Controls

- invalid mesh topology -> fail early with mesh diagnostics
- non-convergent solve -> mark failed with solver residual details
- coordinate mismatch -> block publishing and flag registration check
- surrogate uncertainty above threshold -> require fallback/full solve
