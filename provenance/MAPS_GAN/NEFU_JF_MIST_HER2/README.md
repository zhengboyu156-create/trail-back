# MAPS-GAN NEFU-JF and MIST-HER2 table provenance

Result records are grouped by dataset, configuration and tested round. They include scalar metrics, exact local metrics-source path/hash, checkpoint path/hash, split/image count where recorded, and the rounded values visible in the supplied table. Checkpoint files and prediction images are not uploaded.

The six NEFU-JF rows match local metrics artifacts at epoch 50; additional available rounds are included by configuration. MIST-HER2 rows 1, 3, and 4 have local metrics and checkpoint sources. For row 1, screenshot Rave=0.852 differs from archived R_ave proxy=0.8533. For row 4, screenshot Rave=0.717 matches source R_p, while source R_ave=0.7893. Both source and table values are retained. A separate top50/2CDM HER2 evaluation is included as supplemental because the screenshot cell is blank.

- [All results](results_manifest.json)
- [M2PL checkpoint only; no screenshot metric](checkpoint_only_manifest.json)
