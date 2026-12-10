# CUT — MIST PR / Ki67

Checkpoint binaries are not included. See the dataset/epoch records and the master manifest.

## PR

- [epoch_050](PR/epoch_050.json) — `50_net_G.pth`, 45570633 bytes, SHA-256 `1fcf6c15c594d2080c41d47366f6b9bf601e978592de812597ee724291493b7d`
- [latest](PR/latest.json) — `latest_net_G.pth`, 45570633 bytes, SHA-256 `1fcf6c15c594d2080c41d47366f6b9bf601e978592de812597ee724291493b7d`

## KI67

- [epoch_050](KI67/epoch_050.json) — `50_net_G.pth`, 45570633 bytes, SHA-256 `2c5d9671262d5caf80432e8b9fdb887dd3406b5d672834ca0a17a90f7ea8ae74`
- [latest](KI67/latest.json) — `latest_net_G.pth`, 45570633 bytes, SHA-256 `2c5d9671262d5caf80432e8b9fdb887dd3406b5d672834ca0a17a90f7ea8ae74`

## Evaluation results

Each result record distinguishes the checkpoint selected by the inference command from other files that happened to be present. If the run selected `latest`, a numeric epoch is assigned only when its SHA-256 matches a numbered checkpoint.
- [PR latest](PR/results/latest.json)
- [KI67 latest](KI67/results/latest.json)
