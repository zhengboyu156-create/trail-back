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
