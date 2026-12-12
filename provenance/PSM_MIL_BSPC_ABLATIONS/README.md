# BSPC manuscript ablation provenance

This directory audits all 78 dataset-by-condition cells in the current `Manuscript_BSPC(1).tex`. The manuscript source SHA-256 and original local archive location are recorded in [`source_manifest.json`](source_manifest.json).

## Full 78-cell audit

- [`ablation_table_78.csv`](ablation_table_78.csv) records the manuscript values, locally observed five-fold statistics, candidate run and metric mode, checkpoint destination, evidence IDs, and the row-level reconciliation status.
- [`table78_raw_evidence_index.csv`](table78_raw_evidence_index.csv) maps each table cell to its copied five-fold metric JSONs, run configuration, and available aggregate run files. It covers 77 unique run-and-metric-mode evidence sets across 83 table-cell links.
- [`table_cell_checkpoint_manifest.csv`](table_cell_checkpoint_manifest.csv) records each candidate fold checkpoint path, availability, file size, and SHA-256. It contains 415 table-cell/evidence/fold records, including 385 verified candidate checkpoint hashes and 30 missing checkpoint records.
- [`table78_raw/`](table78_raw/) contains the referenced aggregate metrics and configuration evidence. It excludes model weight files.

The comparison checks the rounded manuscript means against five-fold metrics and each reported standard deviation against either the population or sample standard deviation. A same-name directory, near match, or metric assembled from multiple runs is not counted as an exact run match.

| Audit status | Cells | Meaning |
| --- | ---: | --- |
| Exact metrics and five fold checkpoints | 67 | One local metric mode reproduces the manuscript row, and all five selected fold checkpoint files were found and hashed. |
| Exact metrics, checkpoints missing | 6 | The five-fold metrics reproduce the table, but the configured local checkpoint destination has no matching weight files. |
| Candidate found, no exact metric match | 2 | Local candidate runs and weights exist, but their five-fold statistics do not reproduce the table cell. |
| Metric-mode composite | 1 | BRACS7 5× text=no uses means matching `test_auc` and standard deviations matching `test_best`; no single mode reproduces the row. |
| Multi-run composite | 1 | BRACS7 5×+10× appears to combine the standard run's AUC/standard deviations with the prompt-optimized run's BACC/F1m means. |
| Same-name run, no exact metric match | 1 | A BRCA4 Shared-text run exists, but none of its recorded metric modes reproduces the manuscript row. |

Eleven cells do not yet have a complete exact metric-and-checkpoint match. Six have exact metrics but missing fold weights: BRACS7 20× text=yes and five BRACS7 auxiliary-loss settings. The other five lack a single matching run: BRACS3 5×+20×, BRACS3 10×+20×, BRCA4 Shared text, BRACS7 5× text=no, and BRACS7 5×+10×. BRACS3 auxiliary lambda=0.45 is now matched to the organized `5x10x20x_text_aux045_rerun` run; its config confirms lambda=0.45, the `test_best` five-fold metrics reproduce the table row, and all five selected checkpoints have verified SHA-256 values. The earlier auxiliary-0.40 candidate is retained in the evidence index as a nonmatching candidate.

## Earlier focused evidence manifests

[`experiment_manifest.csv`](experiment_manifest.csv) and [`checkpoint_manifest.csv`](checkpoint_manifest.csv) preserve the individually recovered runs from the initial focused pass. The complete current table audit and newly verified BRACS3 lambda=0.45 run are recorded in the three table-specific files above.

## Public repository contents

This repository is public. The upload includes aggregate metrics, run configurations, provenance paths, and checkpoint hashes. It excludes model weights, feature embeddings, images, arrays, split CSVs, and per-slide predictions. [`UPLOAD_SCOPE.json`](UPLOAD_SCOPE.json) lists inclusion and exclusion rules; [`UPLOAD_SHA256SUMS.csv`](UPLOAD_SHA256SUMS.csv) provides checksums for uploaded files.
