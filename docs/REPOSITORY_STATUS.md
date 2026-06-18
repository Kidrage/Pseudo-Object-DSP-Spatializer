# Repository Status

## Role

This repository is the standalone pseudo-object DSP spatializer.

It was split from `Kidrage/DSP-Spacializer` so that the original repository can
remain the stable fixed-channel 4.0 / binaural / diagnostics mainline.

## Migration

- Migration date: 2026-06-18
- Source repository: `https://github.com/Kidrage/DSP-Spacializer`
- Source branch: `Pseudo-Object`
- Source commit imported: `13f2e6d791093b938a8a8a142f8e2b9d9342640d`
- Destination repository: `https://github.com/Kidrage/Pseudo-Object-DSP-Spatializer`
- Destination import commit: recorded in this repository history after
  migration.

## Branch Policy

- `main` is the active pseudo-object development branch.
- Keep pseudo-object scene metadata, object-layer export, DBAP, 2D VBAP, and
  hybrid renderer work here.
- The stable fixed-channel mainline lives at
  `https://github.com/Kidrage/DSP-Spacializer`.
- The old source `Pseudo-Object` branch should be treated as an archive unless
  it is explicitly cleaned up later.

## Validation Commands

```bash
python -m compileall .
python generate_test_audio.py
python run_spatializer.py input_audio/test_input.wav --preset-mode auto_acoustic --output-mode 4ch --out-dir /tmp/pseudo_dest_legacy_verify
python run_spatializer.py input_audio/test_input.wav --preset-mode auto_acoustic --output-mode both --export-pseudo-scene --decode-pseudo-scene --pseudo-renderer hybrid_vbap_v1 --out-dir /tmp/pseudo_dest_pseudo_verify
python -m pytest -q
```

## Required Pseudo-Object Surface

- `object_decoder.py`
- `pseudo_object_scene.py`
- `pseudo_object_schema.py`
- `object_audio_export.py`
- `scene_diagnostics.py`
- `speaker_layout.py`
- `renderers/base.py`
- `renderers/dbap_renderer.py`
- `renderers/vbap_2d.py`
- `renderers/hybrid_renderer.py`

## Known Limitations

- Pseudo objects are DSP-derived spatial-function objects, not clean stems.
- This is not official Atmos ADM.
- Speaker calibration is experimental and not production-ready.
- The retained legacy fixed 4.0 path is present for comparison, not as the
  stable product mainline.
