# PSPStain — MIST PR / Ki67

Checkpoint binaries are not included. See the dataset/epoch records and the master manifest.

## PR

- [epoch_080](PR/epoch_080.json) — `80_net_G.pth`, 31574529 bytes, SHA-256 `20c7f84fadda3d2ca6d85aed76b1f93e9b847452143595a7c8826d8ec3d6b76d`
- [latest](PR/latest.json) — `latest_net_G.pth`, 31574529 bytes, SHA-256 `20c7f84fadda3d2ca6d85aed76b1f93e9b847452143595a7c8826d8ec3d6b76d`

## KI67

- [epoch_080](KI67/epoch_080.json) — `80_net_G.pth`, 31574529 bytes, SHA-256 `95352291e9358170e922cd396740156a3a64346f2277a2d08597fc642d4b24dc`
- [latest](KI67/latest.json) — `latest_net_G.pth`, 31574529 bytes, SHA-256 `95352291e9358170e922cd396740156a3a64346f2277a2d08597fc642d4b24dc`

## Evaluation results

Each result record distinguishes the checkpoint selected by the inference command from other files that happened to be present. If the run selected `latest`, a numeric epoch is assigned only when its SHA-256 matches a numbered checkpoint.
- [PR latest](PR/results/latest.json)
- [KI67 latest](KI67/results/latest.json)
