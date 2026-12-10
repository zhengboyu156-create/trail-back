# CycleGAN — MIST PR / Ki67

Checkpoint binaries are not included. See the dataset/epoch records and the master manifest.

## PR

- [latest](PR/latest.json) — `latest_net_G_A.pth`, 45531635 bytes, SHA-256 `39086ca8ae7f615c6e11d3bccb21883022dd82ca313872131b6ad3455100d2a1`
- [latest](PR/latest.json) — `latest_net_G_B.pth`, 45531635 bytes, SHA-256 `781a06f8f35be96dcec2dfd3ce37c427aaaa49fe1d4d3eb5f7c0e2d93d0b9e09`

## KI67

- [latest](KI67/latest.json) — `latest_net_G_A.pth`, 45531635 bytes, SHA-256 `3f695ae223ffd34197530fb7f263dca7f286d8d30d678bc9ced716de259f28ac`
- [latest](KI67/latest.json) — `latest_net_G_B.pth`, 45531635 bytes, SHA-256 `967735f9fa130deaf17c3d3d7b56b42b7924c5847d950fdbdf4943e8467b29e0`

## Evaluation results

Each result record distinguishes the checkpoint selected by the inference command from other files that happened to be present. If the run selected `latest`, a numeric epoch is assigned only when its SHA-256 matches a numbered checkpoint.
- [PR latest](PR/results/latest.json)
- [KI67 latest](KI67/results/latest.json)
