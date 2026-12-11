# Week 11 ablation provenance

Seven previously unindexed PR/ER table entries are linked here to local evaluation JSON, numbered checkpoints, SHA-256 values, validation-list hashes and prediction directories. No model weights, prediction images or arrays are included.

| Slide row | Dataset | Epoch | Record |
|---:|---|---:|---|
| 2 | MIST-PR | 40 | [MIST-PR/row02_epoch40.json](MIST-PR/row02_epoch40.json) |
| 2 | MIST-ER | 45 | [MIST-ER/row02_epoch45.json](MIST-ER/row02_epoch45.json) |
| 3 | MIST-PR | 40 | [MIST-PR/row03_epoch40.json](MIST-PR/row03_epoch40.json) |
| 4 | MIST-PR | 45 | [MIST-PR/row04_epoch45.json](MIST-PR/row04_epoch45.json) |
| 5 | MIST-PR | 45 | [MIST-PR/row05_epoch45.json](MIST-PR/row05_epoch45.json) |
| 6 | MIST-PR | 45 | [MIST-PR/row06_epoch45.json](MIST-PR/row06_epoch45.json) |
| 6 | MIST-ER | 40 | [MIST-ER/row06_epoch40.json](MIST-ER/row06_epoch40.json) |

Discrepancies retained explicitly: row 2 MIST-ER slide Rave=0.812 vs local JSON R_ave=0.851243; row 4 MIST-PR slide FID=57.721 vs local JSON FID=57.927999; row 5 MIST-PR slide Rave=0.865 vs local JSON R_ave=0.864455. Other listed metrics align at displayed precision. These records preserve both source and screenshot values without selecting a formal result.
