# BSPC manuscript CONCH ablation provenance

This record contains the locally recovered run evidence for the CONCH ablation rows in `Manuscript_BSPC(1).tex`. The source manuscript SHA-256 and the local archive location are recorded in [`source_manifest.json`](source_manifest.json).

The manifest covers the runs explicitly recovered and compared in this pass; it does not claim that all 78 ablation table cells have a verified matching checkpoint.

## What is recorded

- [`experiment_manifest.csv`](experiment_manifest.csv) lists each recovered run and metric mode, the observed five-fold mean and population and sample standard deviations, the manuscript target, the local run directory, checkpoint availability, and the recovery status.
- [`checkpoint_manifest.csv`](checkpoint_manifest.csv) lists the fold checkpoint selected by each metric record, its local path, byte size, and SHA-256. Checkpoint binaries are not included in this repository.
- [`raw/`](raw/) contains the selected five-fold aggregate metric JSON files, run configurations, and available aggregate result/configuration text files. Split lists, per-slide predictions, images, arrays, and model weights are excluded.
- [`UPLOAD_SHA256SUMS.csv`](UPLOAD_SHA256SUMS.csv) contains hashes for the uploaded raw files. [`UPLOAD_SCOPE.json`](UPLOAD_SCOPE.json) records the inclusion and exclusion rules.

All metric values in the manifest are percentages. Both population and sample standard deviations are reported over the five folds because the manuscript's rows use different conventions. The fold JSONs retain the underlying values and checkpoint selection metadata.

## Exact metric and weight matches recovered

The current manuscript values match locally available five-fold metric records and corresponding fold checkpoints for:

- BRACS7: Random Semantic, Class-shuffled Semantic, No Prototype Prediction, and Shared text.
- BRACS3: Shared text.

Three local BRACS7 5× text=no directories contain the same five-fold metrics and weights, but no single metric mode reproduces the manuscript row: its AUC, BACC, and F1m means match `test_auc`, while the three standard deviations match `test_best`. Both metric modes and their selected checkpoint hashes are listed. The identical records do not establish independent repetitions.

## Rows that remain unresolved

- **BRACS7 20× text=yes:** the exact five-fold metrics are present, but the metrics directory contains no checkpoint binaries. Its recorded checkpoint destination, `D:\bracs7\BBBout\ABMIL_TEXT_newspilt\ABMIL_TEXT_newspilt_s2021`, was absent during the local search. A separate 20× rerun has weights but does not reproduce the manuscript values.
- **BRACS7 5×+10× fusion:** the manuscript row is not reproduced by one local run. The standard run supplies the AUC and the three standard deviations; the prompt-optimized run supplies the BACC and F1m means. Both component runs and their weights are recorded separately.
- **BRCA4 Shared text:** a same-name run and weights are present, but none of its five available metric modes reproduces the manuscript row.

These rows are marked as unresolved or component evidence in `experiment_manifest.csv`; no near match is presented as the corresponding experiment.

## Public repository scope

The repository is public. Uploaded files contain run configurations, aggregate metrics, local file paths, and checkpoint hashes. No model weights, feature embeddings, images, split CSVs, or per-slide predictions are uploaded.
