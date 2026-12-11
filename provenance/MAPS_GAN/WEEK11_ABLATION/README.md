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

Remaining discrepancy: row 2 MIST-ER FID is 41.533 in the corrected slide and 41.531573 in the local metrics JSON (difference about 0.0014). The three previously flagged Rave/FID values were corrected in the slide and now align with the local records at displayed precision.
