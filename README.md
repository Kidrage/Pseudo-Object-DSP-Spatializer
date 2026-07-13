# Pseudo-Object DSP Spatializer

An experimental stereo spatializer that turns DSP-derived layers into a small,
explainable pseudo-object scene. It can export scene metadata and object-layer
audio, then render the scene to a fixed quad 4.0 layout with DBAP, horizontal
2D VBAP, or a hybrid spread-VBAP decoder.

> [!IMPORTANT]
> Pseudo objects are spatial-function layers, not source-separated instruments,
> clean stems, or official Atmos/ADM objects. This repository is a research
> testbed, not a production speaker-calibration or delivery system.

## What is included

- A versioned `pseudo_object_spatial_v1` scene schema with provenance,
  positions, spread, diffuseness, routing constraints, and decoder hints.
- Six required pseudo-object roles derived from the existing DSP layer graph.
- Per-object WAV export for inspection and downstream renderer experiments.
- DBAP, 2D VBAP, and hybrid pseudo-object decoders.
- A retained fixed 4.0 and binaural path for comparison and A/B checks.
- Spatial-quality diagnostics, threshold checks, and batch reports.

## Signal flow

```text
stereo input
  -> analysis + preset resolution + DSP layer extraction
       |-> legacy 4.0 renderer -> spatial safety -> energy match -> limiter
       `-> pseudo-object scene + six object-layer WAVs
            -> DBAP / 2D VBAP / hybrid decoder -> experimental quad 4.0
```

The legacy 4.0 output is the mastered comparison path. The current
`*_pseudo_quad_*_4ch.wav` output is the direct pseudo-object decoder feed: it
does **not yet** receive the legacy path's post-render spatial safety, reference
energy matching, or final limiter. Treat pseudo quad renders as A/B and research
artifacts rather than final masters.

## Pseudo-object model

Every V1 scene contains these six objects:

| Object ID | Format | Spatial function |
| --- | --- | --- |
| `bass_anchor` | mono | Keeps low-frequency weight anchored at the front |
| `front_core` | stereo | Preserves the main front image and vocal-safe stereo bed |
| `side_width` | mono | Carries lateral width with guarded, low-rate motion metadata |
| `rear_ambience` | mono | Provides diffuse rear envelopment |
| `high_air` | mono | Adds guarded high-frequency ambience toward the rear |
| `low_body_support` | mono | Retains warm, low-body support near the front |

The exported WAVs contain pre-mastering DSP layer material. They are not
isolated vocals, drums, or instruments.

## Requirements

- Python 3.10 or newer
- NumPy, SciPy, and SoundFile
- librosa/audioread for fallback loading of compressed formats
- pytest for the test suite

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install numpy scipy soundfile librosa pytest
```

WAV, FLAC, AIFF, OGG, MP3, and M4A are recognized. MP3/M4A support depends on
the local audio backend; some systems also require FFmpeg.

## Quick start

Generate the repository's test signal:

```bash
python generate_test_audio.py
```

Run the retained legacy 4.0 path:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode 4ch \
  --out-dir outputs
```

Export a pseudo-object scene and decode it with the hybrid renderer:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode both \
  --export-pseudo-scene \
  --decode-pseudo-scene \
  --pseudo-renderer hybrid_vbap_v1 \
  --out-dir outputs
```

Export only the scene metadata and object-layer audio:

```bash
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --pseudo-scene-only \
  --out-dir outputs
```

Run `python run_spatializer.py --help` for all preset, binaural, diagnostics,
quality-report, and renderer options. If no input path is provided, the CLI
uses the batch settings in [`config_center.py`](config_center.py).

## Renderer modes

| CLI value | Behavior |
| --- | --- |
| `dbap_quad_v1` | Distance-based amplitude-panning fallback |
| `vbap_2d_v1` | Horizontal 2D VBAP for sharper point-like objects |
| `hybrid_vbap_v1` | CLI default; stereo-bed handling plus VBAP/spread VBAP selected by object type and diffuseness |

All V1 decoders currently require the default quad channel order
`[LF, RF, LB, RB]`:

```text
LF -45 deg     RF +45 deg
LB -135 deg    RB +135 deg
```

Scene azimuth uses `0 deg = front`, `+90 deg = right`, `-90 deg = left`, and
`180 deg = rear`; elevation `0 deg` is ear level. Radius `0` is the listener
center and `1` is the nominal speaker ring.

The speaker-layout contract includes `gain_trim_db` and `delay_ms`. V1 applies
gain trims, but sample delay is reserved for future calibration and is not yet
implemented.

## Outputs

A pseudo-object run can produce:

```text
outputs/<song>_<preset>_4ch.wav
outputs/<song>_<preset>_binaural_4p0.wav
outputs/<song>_<preset>_pseudo_scene.json
outputs/<song>_<preset>_objects/
  bass_anchor.wav
  front_core.wav
  side_width.wav
  rear_ambience.wav
  high_air.wav
  low_body_support.wav
outputs/<song>_<preset>_pseudo_quad_<dbap|vbap|hybrid>_4ch.wav
outputs/<song>_<preset>_diagnostics.json
outputs/batch_manifest.json
```

Diagnostics include the resolved preset and routing, output paths, legacy
spatial-safety and quality metrics, pseudo-scene summaries, and per-object
decoder gains when pseudo decoding is enabled.

## Current limitations

- Pseudo objects are DSP-derived functional layers, not source separation.
- The pseudo scene format is project-specific and is not Atmos ADM.
- V1 decoding supports only the default `[LF, RF, LB, RB]` quad layout.
- `delay_ms` is metadata only; arbitrary physical-layout alignment is not
  implemented.
- Pseudo quad exports currently bypass the legacy path's mastering and safety
  stages.
- Binaural/CTC speaker experiments are listener-position dependent and should
  not be treated as shared-room calibration.

## Repository map

- [`run_spatializer.py`](run_spatializer.py): CLI and end-to-end processing.
- [`pseudo_object_schema.py`](pseudo_object_schema.py): scene format and
  validation.
- [`pseudo_object_scene.py`](pseudo_object_scene.py): six-object scene builder.
- [`object_audio_export.py`](object_audio_export.py): object-layer construction
  and WAV export.
- [`object_decoder.py`](object_decoder.py): renderer selection and dispatch.
- [`speaker_layout.py`](speaker_layout.py): default quad 4.0 descriptor.
- [`renderers/`](renderers): DBAP, 2D VBAP, hybrid, and shared layout helpers.
- [`renderer_4ch.py`](renderer_4ch.py): retained fixed 4.0 comparison renderer.
- [`spatial_safety.py`](spatial_safety.py): quality metrics and rear-channel
  safety.
- [`batch_spatial_diagnostics.py`](batch_spatial_diagnostics.py): batch reports.
- [`tests/`](tests): schema, renderer, CLI, diagnostics, and safety tests.

## Validation

```bash
python scripts/check_text_integrity.py
python -m pytest -q
```

For end-to-end smoke checks:

```bash
python generate_test_audio.py
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode 4ch \
  --out-dir /tmp/pseudo_dest_legacy_verify
python run_spatializer.py input_audio/test_input.wav \
  --preset-mode auto_acoustic \
  --output-mode both \
  --export-pseudo-scene \
  --decode-pseudo-scene \
  --pseudo-renderer hybrid_vbap_v1 \
  --out-dir /tmp/pseudo_dest_pseudo_verify
```

## Repository relationship

This repository is the active pseudo-object experimental line. The stable
fixed-channel 4.0/binaural mainline remains
[`Kidrage/DSP-Spacializer`](https://github.com/Kidrage/DSP-Spacializer). The
historical `Pseudo-Object` branch in that source repository is treated as an
archive after the split.

See [`docs/REPOSITORY_STATUS.md`](docs/REPOSITORY_STATUS.md) for migration and
branch-policy details.
