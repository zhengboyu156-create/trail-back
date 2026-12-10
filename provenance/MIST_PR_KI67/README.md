# MIST PR / Ki67 checkpoint provenance

Records are grouped by method, then dataset, then checkpoint epoch. Each JSON record includes the original checkpoint filename, its locally verified absolute path, byte size, and SHA-256. Checkpoint binaries, generated images, and feature arrays are excluded.

## Methods

- [ASP](ASP/README.md)
- [CUT](CUT/README.md)
- [CycleGAN](CycleGAN/README.md)
- [M2PL-GAN](M2PL-GAN/README.md)
- [MAPS-GAN](MAPS-GAN/README.md)
- [PSPStain](PSPStain/README.md)
- [SimGan](SimGan/README.md)

## Master manifest

[checkpoint_manifest.json](checkpoint_manifest.json) contains all checkpoint records, with one row per source file. `latest` filenames are preserved and not treated as a numeric epoch.

## Completed evaluation records

Result JSONs link each metrics summary to the inference status, selected checkpoint file (separate from other checkpoint files present), numeric epoch where SHA-256 proves an alias, metrics source, and local paths. MAPS-GAN round-specific results are included for all locally verified completed rounds.

[Open results manifest](results_manifest.json)

## M2PL row in the source table

The screenshot has no numeric result for M2PL. Its PR and Ki67 checkpoint provenance is recorded, but no M2PL result record is added as if it had been measured in that table.
