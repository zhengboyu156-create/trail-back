# ASP — MIST PR / Ki67

Checkpoint binaries are not included. See the dataset/epoch records and the master manifest.

## PR

- [epoch_040](PR/epoch_040.json) — `40_net_G.pth`, 31574529 bytes, SHA-256 `d3f53ee3ba013ad24649d230629aa8cffe69c88f3415f3326020ab51f1f1286e`
- [latest](PR/latest.json) — `latest_net_G.pth`, 31574529 bytes, SHA-256 `d3f53ee3ba013ad24649d230629aa8cffe69c88f3415f3326020ab51f1f1286e`

## KI67

- [epoch_040](KI67/epoch_040.json) — `40_net_G.pth`, 31574529 bytes, SHA-256 `7ae2b6dcaef515b01ae50b0e7702c8e98c3dc2a9d96ab04eb18bb81674b3039c`
- [latest](KI67/latest.json) — `latest_net_G.pth`, 31574529 bytes, SHA-256 `7ae2b6dcaef515b01ae50b0e7702c8e98c3dc2a9d96ab04eb18bb81674b3039c`

## Evaluation results

Each result record distinguishes the checkpoint selected by the inference command from other files that happened to be present. If the run selected `latest`, a numeric epoch is assigned only when its SHA-256 matches a numbered checkpoint.
- [PR latest](PR/results/latest.json)
- [KI67 latest](KI67/results/latest.json)
