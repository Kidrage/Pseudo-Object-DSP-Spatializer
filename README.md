# Pseudo-Object DSP Spatializer

Standalone experimental pseudo-object version of the original
DSP-Spacializer project.

This repository converts stereo audio into DSP-derived spatial-function layers,
exports pseudo-object scene metadata, optionally exports object-layer audio, and
decodes pseudo scenes to fixed speaker layouts using DBAP, 2D VBAP, and hybrid
pseudo-object renderers.

Pseudo objects are not clean stems and not source-separated instruments. They
are spatial-function objects derived from DSP layers.

## What This Repo Is

- A pseudo-object scene metadata exporter.
- An object-layer audio export pipeline for DSP-derived layer material.
- A DBAP / 2D VBAP / hybrid pseudo-object renderer testbed.
- A legacy fixed 4.0 DSP path retained for comparison and A/B checks.
- An experimental spatial renderer research repo.

## What This Repo Is Not

- Not clean source separation.
- Not official Atmos ADM.
- Not production-ready speaker calibration.
- Not the stable fixed-channel mainline repo.

## Repository Relationship

- Stable fixed-channel mainline:
  `https://github.com/Kidrage/DSP-Spacializer`
- Pseudo-object experimental line:
  `https://github.com/Kidrage/Pseudo-Object-DSP-Spatializer`

The source repository's historical `Pseudo-Object` branch is treated as an
archive after this split. New pseudo-object work should happen in this repo.

## Install

```bash
python -m pip install numpy librosa soundfile scipy pytest
```

## Quick Start

Generate test audio:

```bash
python generate_test_audio.py
```

Run the retained legacy 4ch path:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode 4ch
```

Export and decode a pseudo-object scene with the hybrid renderer:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode both \
  --export-pseudo-scene \
  --decode-pseudo-scene \
  --pseudo-renderer hybrid_vbap_v1
```

Export pseudo-object metadata and object-layer audio only:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --pseudo-scene-only
```

## Key Outputs

Typical output files include:

```text
outputs/<song>_<preset>_4ch.wav
outputs/<song>_<preset>_binaural_4p0.wav
outputs/<song>_<preset>_pseudo_scene.json
outputs/<song>_<preset>_objects/*.wav
outputs/<song>_<preset>_pseudo_quad_hybrid_4ch.wav
outputs/<song>_<preset>_diagnostics.json
```

`*_objects/*.wav` files are DSP layer material for renderer experiments. They
are not isolated vocals, drums, instruments, or Atmos objects.

## Renderer Modes

- `dbap_quad_v1`: distance-based amplitude panning fallback.
- `vbap_2d_v1`: horizontal 2D VBAP for sharper point-like pseudo objects.
- `hybrid_vbap_v1`: recommended mode combining stereo-bed handling, VBAP, and
  spread VBAP according to object type and diffuseness.

## Main Files

- `run_spatializer.py`: main CLI for legacy and pseudo-object rendering.
- `pseudo_object_schema.py`: pseudo-object scene schema helpers.
- `pseudo_object_scene.py`: scene builder and object-layer export routing.
- `object_audio_export.py`: object-layer WAV export helpers.
- `object_decoder.py`: pseudo-object renderer dispatch.
- `speaker_layout.py`: default quad 4.0 speaker layout descriptors.
- `renderers/`: DBAP, 2D VBAP, and hybrid renderer implementations.
- `renderer_4ch.py`: retained fixed 4.0 legacy renderer.
- `spatial_safety.py`: quality metrics and rear-channel safety.
- `batch_spatial_diagnostics.py`: batch quality reports.

## Validation

```bash
python -m compileall .
python generate_test_audio.py
python run_spatializer.py input_audio/test_input.wav --preset-mode auto_acoustic --output-mode 4ch --out-dir /tmp/pseudo_dest_legacy_verify
python run_spatializer.py input_audio/test_input.wav --preset-mode auto_acoustic --output-mode both --export-pseudo-scene --decode-pseudo-scene --pseudo-renderer hybrid_vbap_v1 --out-dir /tmp/pseudo_dest_pseudo_verify
python -m pytest -q
```

See `docs/REPOSITORY_STATUS.md` for split status and branch policy.
