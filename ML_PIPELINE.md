# Cerebrax ML Pipeline

## Scope

This document covers medical imaging ingestion through segmentation outputs, including MONAI bundle inference and fine-tuning pathways.

## Pipeline Stages

1. ingestion
2. preprocessing
3. segmentation inference
4. postprocessing and reconstruction handoff
5. registration/coordinate mapping
6. feature extraction handoff to prediction layer

## Ingestion

Accepted inputs:

- DICOM series
- NIfTI volumes
- curated demo sample data

Ingestion tasks:

- file type and completeness checks
- metadata extraction (modality, spacing, orientation, affine)
- de-identification hooks
- conversion to internal volume representation

## Preprocessing

Typical transforms:

- intensity normalization
- resampling to model-compatible voxel spacing
- optional cropping and foreground targeting
- tensor formatting and channel normalization

Preprocessing output should preserve coordinate provenance for downstream mesh/simulation alignment.

## Segmentation Inference (MONAI / PyTorch)

Cerebrax uses MONAI bundle execution semantics for reproducible inference.

Current workspace includes example bundle assets under:

- `bundles/spleen_ct_segmentation/configs`
- `bundles/spleen_ct_segmentation/models`

Inference command pattern:

```bash
python -m monai.bundle run --config_file configs/inference.json
```

TensorRT variant:

```bash
python -m monai.bundle run --config_file "['configs/inference.json','configs/inference_trt.json']"
```

## Postprocessing and Reconstruction Handoff

Segmentation outputs:

- binary or multi-label masks
- confidence or probability summaries
- model/version metadata

Downstream handoff:

- mask files for geometry service
- label maps for UI overlays
- confidence metadata for caveat messaging

## Fine-Tuning Path

Bundle-based training path:

```bash
python -m monai.bundle run --config_file configs/train.json
```

Multi-GPU training path:

```bash
torchrun --standalone --nnodes=1 --nproc_per_node=2 -m monai.bundle run --config_file "['configs/train.json','configs/multi_gpu_train.json']"
```

Evaluation path:

```bash
python -m monai.bundle run --config_file "['configs/train.json','configs/evaluate.json']"
```

Fine-tuning governance:

- track dataset version and split provenance
- version model artifacts and config bundles together
- record eval metrics before promotion
- keep inference and training configs immutable per release tag

## Brain Adaptation Notes

The included bundle is a packaging example. Cerebrax brain workflows should replace target labels and transforms with neuro-focused pipelines while preserving bundle packaging discipline:

- trained weights
- configs
- metadata
- usage docs

## Output Contracts to Simulation/Risk Layers

Required outputs:

- mask artifact paths
- label schema and confidence metadata
- coordinate mapping metadata (affine/spacing/orientation)
- model identity (`model_name`, `model_version`, `config_hash`)
