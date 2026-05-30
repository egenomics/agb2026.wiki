# Diversity Analysis Metrics Process

## Overview

This module takes the outputs from **Group B** and produces
alpha and beta diversity metrics for downstream rarefaction analysis and clinical visualization.

It is implemented as a Nextflow pipeline composed of three sequential processes:
`prepare_inputs` → `get_sampling_depth` → `diversity_analysis`.

---

## Inputs

Raw files from Group B placed in the `data/` folder:

| File | Description |
|---|---|
| `asv_table.tsv` | ASV feature table (samples × features, TSV format) |
| `rep-seqs.fasta` | Representative sequences for each ASV |
| `sample-metadata.tsv` | Sample metadata with clinical and experimental covariates |

---

## Pipeline Steps

### Step 1 — `prepare_inputs`

Converts raw Group B outputs into QIIME2 artifacts and builds the phylogenetic tree.

1. Converts `asv_table.tsv` → `table.biom` (HDF5 BIOM format)
2. Imports `table.biom` → `table.qza` (`FeatureTable[Frequency]`)
3. Imports `rep-seqs.fasta` → `rep-seqs.qza` (`FeatureData[Sequence]`)
4. Builds a rooted phylogenetic tree via MAFFT + FastTree:
   - `aligned-rep-seqs.qza`
   - `masked-aligned-rep-seqs.qza`
   - `unrooted-tree.qza`
   - `rooted-tree.qza`
5. Filters `table.qza` to only samples present in `sample-metadata.tsv` → `table_filtered.qza`

---

### Step 2 — `get_sampling_depth`

Automatically calculates an appropriate rarefaction depth from the filtered feature table.

**Method:**
1. Exports the filtered table to BIOM and summarizes read counts per sample
2. Sorts all sample counts and computes **Q1** (25th percentile) as a low-read outlier threshold
3. Discards samples below Q1
4. Sets `sampling_depth = 90% of the minimum count among retained samples`

This approach removes low-quality outlier samples while preserving the majority of samples
and avoiding an artificially low rarefaction depth.

**Output:** `sampling_depth.txt`, a single integer value used downstream.

---

### Step 3 — `diversity_analysis`

Runs QIIME2 core diversity analysis on the filtered table at the calculated sampling depth.

**Alpha diversity metrics** (within-sample diversity):

| Metric | Description |
|---|---|
| Shannon | Accounts for both richness and evenness |
| Observed Features | Number of unique ASVs per sample |
| Faith | Phylogenetic diversity (branch length sum) |
| Simpson | Dominance-weighted diversity index |

**Beta diversity metrics** (between-sample diversity):

| Metric | Description |
|---|---|
| Weighted UniFrac | Phylogenetic distance weighted by abundance |
| Bray-Curtis | Compositional dissimilarity based on abundance |

Each metric is exported from `.qza` to `.tsv` format for downstream use.

---

## Outputs to Rarefaction Module

The rarefaction module receives the following inputs directly
from this module:

| Input | Source | Description |
|---|---|---|
| `tables` | `core_metrics_output/rarefied_table.qza` | Rarefied feature table |
| `phylogeny` | `rooted-tree.qza` | Rooted phylogenetic tree |
| `metadata` | `sample-metadata.tsv` | Sample metadata |
| `diversity_table_dir` | `diversity_table/` | Full diversity table directory (all metrics) |
| `sampling_depth_file` | `sampling_depth.txt` | Auto-calculated sampling depth |

> The entire `diversity_table/` directory is passed as a single input to avoid filename
collisions between `alpha-diversity.tsv` files from different metrics.

---

## Container

All processes run inside the QIIME2 Singularity container: qiime2-amplicon-2026.1.sif
