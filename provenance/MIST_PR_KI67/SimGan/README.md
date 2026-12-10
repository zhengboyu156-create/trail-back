# SimGan — MIST PR / Ki67

Checkpoint binaries are not included. See the dataset/epoch records and the master manifest.

## PR

- [epoch_110](PR/epoch_110.json) — `110_net_G.pth`, 31404991 bytes, SHA-256 `09022a18c4e2e1536dafab0ace0bd013b2dc0cd6de18c6d6aa8bdb786f278d22`
- [latest](PR/latest.json) — `latest_net_G.pth`, 31404986 bytes, SHA-256 `ac5e118172323446c90b21a6290e9643f6308cc2568a8e4ddb3980d3724c3218`

## KI67

- [epoch_110](KI67/epoch_110.json) — `110_net_G.pth`, 31404989 bytes, SHA-256 `c42520506a1321b7417de606faab581d1a0fea8e5fc05609d0490162e5a81f1e`
- [latest](KI67/latest.json) — `latest_net_G.pth`, 31404996 bytes, SHA-256 `4b8a8a7ad5d648215278d9bcfec202bd743ebf99051eeba1810e3aeed701f305`

## Evaluation results

Each result record distinguishes the checkpoint selected by the inference command from other files that happened to be present. If the run selected `latest`, a numeric epoch is assigned only when its SHA-256 matches a numbered checkpoint.
- [PR latest](PR/results/latest.json)
- [KI67 latest](KI67/results/latest.json)
