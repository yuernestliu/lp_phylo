# Entropy revision data

These files accompany the revised manuscript *Structural Compression for Phylogenetic Inference under Alignment Instability and Indel-Rich Evolution*. The [original data archive](../manuscript_experiment_data.zip) contains the initial datasets and analysis files. Download the [Entropy revision data archive](../entropy_revision_data.zip) and extract it. The files described below are in its `revision/` directory.

## Simulation scores and paired tests

- Standard conditions (A1–A5) (`simulation_nrf_A.csv`) includes the CVTree scores recomputed with Markov background subtraction for Figure 5 and Table S4.
- Block translocation (B1–B6) (`simulation_nrf_B.csv`) and indel-dominated evolution (C1–C5) (`simulation_nrf_C.csv`) give the per-replicate nRF scores in manuscript order. The archive labels these groups A1–A6 in SI_Data6 and J1–J5 in SI_Data5, respectively. The archive labels the standard conditions A1–A5 in SI_Data7.
- Simulation statistics (`simulation_statistics.json`) gives the revised tests behind Tables S5, S9 and S12. Each comparison uses Ladderpath-Dice+NJ as the baseline. A positive `mean_diff` indicates that the comparator had higher nRF. The Wilcoxon tests preserve tied ranks, omit zero differences, and apply Holm adjustment within each condition.

Run the table calculation from this directory with Python 3.

```sh
python3 recompute_tables.py '{"A":"simulation_nrf_A.csv","B":"simulation_nrf_B.csv","C":"simulation_nrf_C.csv"}' recomputed.json
```

## Rearrangement-aware comparisons

- Block-translocation summary (`block_translocation_summary.csv`) and paired tests (`block_translocation_paired_tests.csv`) reproduce the aggregate results and diagnostics in Tables S17 and S18. The paired differences are progressiveMauve+ML minus the named comparator.
- Musa nRF scores (`musa_organelle_nrf.csv`) reproduce Table S15. The progressiveMauve+ML trees inferred from mitochondrial genes (`musa_mito_mauve_ml.nwk`) and plastomes (`musa_plastome_mauve_ml.nwk`) are in Newick format. The analysis scored these trees after rooting on *Ensete glaucum*, using the reference topologies of Wu et al. (2021), as described in Supplementary Section S3.3.
