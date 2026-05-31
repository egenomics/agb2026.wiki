# Diversity Analysis

## Table of Contents

1. [Overview](#overview)
2. [Position in the Pipeline](#position-in-the-pipeline)
3. [Repository Structure](#repository-structure)
4. [Inputs](#inputs)
5. [Module 1: Diversity Metrics](#module-1--diversity-metrics)
   - [Step 1: prepare_inputs](#step-1-prepare_inputs)
   - [Step 2: get_sampling_depth](#step-2-get_sampling_depth)
   - [Step 3: diversity_analysis](#step-3-diversity_analysis)
   - [Diversity Metrics: Rationale](#diversity-metrics--rationale)
6. [Module 2: Rarefaction Threshold Selection](#module-2--rarefaction-threshold-selection)
   - [Why Rarefaction?](#why-rarefaction)
   - [Minimum Sample Guard](#minimum-sample-guard)
   - [Step 1: Alpha-Rarefaction Curves](#step-1-alpha-rarefaction-curves)
   - [Step 2: Plateau Detection: select_rarefaction_depth.py](#step-2-plateau-detection--select_rarefaction_depthpy)
   - [Threshold Selection Methods](#threshold-selection-methods)
   - [Step 3: Filtering and Rarefying](#step-3-filtering-and-rarefying)
   - [Step 4: Final Core-Metrics on the Rarefied Table](#step-4-final-core-metrics-on-the-rarefied-table)
7. [Outputs](#outputs)
8. [Running the Pipeline](#running-the-pipeline)
   - [Locally](#locally)
   - [On a SLURM Cluster](#on-a-slurm-cluster)
9. [Configuration Reference](#configuration-reference)
10. [References](#references)

---

## Overview

The diversity analysis takes the ASV feature table, representative sequences, and sample metadata produced by Group B and computes alpha and beta diversity metrics, then automatically determines an appropriate rarefaction depth. It is implemented as a Nextflow pipeline composed of two modules wired together into a single subworkflow (`PHASE2_DIVERSITY`).

```
PHASE2_DIVERSITY
  ├── DIVERSITY_METRICS     (Module 1)
  │     ├── prepare_inputs
  │     ├── get_sampling_depth
  │     └── diversity_analysis
  └── RAREFACTION_THRESHOLD (Module 2)
        or SKIP_RAREFACTION
```

All processes run inside the `quay.io/qiime2/amplicon:2026.1` container (Docker locally, Apptainer on the cluster).

---

## Position in the Pipeline

```
Group B 
    │
    ▼  asv_table.tsv, rep-seqs.fasta, sample-metadata.tsv
Diversity Analysis   
    │
    ▼  rarefied diversity metrics (TSV + QZA)
Group D report
```

---

## Repository Structure

```
phase2_diversity_analysis/
├── main.nf                          # Entry point; defines PHASE2_DIVERSITY subworkflow
├── nextflow.config                  # All parameters, container, and executor settings
├── run.sh                           # Convenience script to launch the pipeline
├── bin/
│   └── select_rarefaction_depth.py  # Auto-selected rarefaction threshold
└── modules/
    ├── module_diversity_metrics/
    │   ├── diversity_analysis.nf    # Processes + DIVERSITY_METRICS subworkflow
    │   └── data/                    # Input files from Group B
    │       ├── asv_table.tsv
    │       ├── rep-seqs.fasta
    │       └── sample-metadata.tsv
    └── module_rarefaction/
        └── select_rarefaction_batches.nf   # Process + RAREFACTION subworkflow
```

---

## Inputs

All input files are placed in `modules/module_diversity_metrics/data/` and configured via `params.data_dir`.

| File | Format | Description |
|---|---|---|
| `asv_table.tsv` | TSV | ASV feature table (samples × features) from Group B |
| `rep-seqs.fasta` | FASTA | Representative sequence for each ASV |
| `sample-metadata.tsv` | TSV | Sample metadata with clinical and experimental covariates |

---

## Module 1: Diversity Metrics

### Step 1: `prepare_inputs`

Converts raw Group B outputs into QIIME2 artifacts and builds the phylogenetic tree.

1. Converts `asv_table.tsv` → `table.biom` (HDF5 BIOM format via `biom convert`)
2. Imports `table.biom` → `table.qza` (`FeatureTable[Frequency]`)
3. Imports `rep-seqs.fasta` → `rep-seqs.qza` (`FeatureData[Sequence]`)
4. Builds a rooted phylogenetic tree with MAFFT + FastTree via `qiime phylogeny align-to-tree-mafft-fasttree`, producing `rooted-tree.qza`
5. Filters `table.qza` to only samples present in `sample-metadata.tsv` → `table_filtered.qza`

---

### Step 2: `get_sampling_depth`

Calculates an appropriate rarefaction depth from `table_filtered.qza`.

**Method:**

1. Exports the filtered table and summarises read counts per sample with `biom summarize-table`
2. Sorts sample counts and computes **Q1** (25th percentile) as a low-read outlier threshold
3. Discards all samples below Q1
4. Sets `sampling_depth = floor(min(retained samples) × 0.90)`

This approach removes outlier low-quality samples while keeping the majority of samples and avoiding an artificially restrictive depth. The result is written to `sampling_depth.txt` as a single integer.

---

### Step 3: `diversity_analysis`

Runs QIIME2 core diversity analysis on `table_filtered.qza` at the calculated sampling depth.

```
qiime diversity core-metrics-phylogenetic
    --p-sampling-depth <depth>
    → rarefied_table.qza, alpha vectors, beta distance matrices, PCoA results, Emperor plots
```

Simpson is computed separately on the rarefied table:

```
qiime diversity alpha --p-metric simpson
```

All `.qza` outputs are exported to `.tsv` format for downstream use.

---

### Diversity Metrics: Rationale

Metrics were selected following Cassol et al. (2025), who grouped alpha diversity metrics into four categories based on an exhaustive theoretical analysis of 65+ microbiome studies. Within each category the simplest representative metric was chosen.

#### Alpha Diversity (within-sample)

| Metric | Category | Description | Rationale |
|---|---|---|---|
| **Observed Features** | Richness | Number of unique ASVs per sample | Simple and easy-to-understand measure of richness |
| **Shannon** | Information | Combines richness and evenness using entropy | One of the most commonly used metrics; reflects both aspects in a single value |
| **Faith's PD** | Phylogenetic | Total branch length of the phylogenetic tree represented in a sample | Only metric that accounts for evolutionary relationships |
| **Simpson** | Evenness | Probability that two randomly selected reads belong to different taxa | Similar to Berger-Parker; useful for measuring community dominance |

#### Beta Diversity (between-sample)

| Metric | Description | Rationale |
|---|---|---|
| **Weighted UniFrac** | Phylogenetic distance weighted by abundance | Provides a balanced view of common and rare taxa; considers both abundance and evolutionary relationships (Fuschi et al., 2025) |
| **Bray-Curtis** | Difference in community composition based on abundance | More sensitive to dominant taxa; useful when abundance differences are biologically important |

---

## Module 2: Rarefaction Threshold Selection

### Why Rarefaction?

Amplicon sequencing often produces large differences in library size, sometimes up to 100-fold between samples in the same study. Because alpha and beta diversity metrics are affected by sequencing depth, samples with more reads can appear more diverse simply because they were sequenced more deeply. To reduce this bias, rarefaction (random subsampling to the same sequencing depth) is commonly used.

Rarefaction has been criticised because it removes some valid data (McMurdie & Holmes, 2014). However, Schloss (2024) showed across 12 published datasets that rarefaction is the only normalization method that consistently corrects for differences in sequencing effort in both alpha and beta diversity analyses. It also maintained the highest statistical power for detecting real biological differences. Repeated rarefaction (Müller et al., 2021) has been suggested as a way to estimate the variation introduced by subsampling, but a single rarefaction at an appropriate depth is still the standard approach.

---

### Minimum Sample Guard

Before running the rarefaction process, the pipeline counts samples in each alpha diversity TSV produced by Module 1 and takes the **minimum** across all four metrics. If this count is below `params.min_batch_size` (default: 15), rarefaction is skipped and `SKIP_RAREFACTION` runs instead, producing a `rarefaction_skipped_report.png` explaining the situation. This prevents statistically meaningless rarefaction curves from being generated on too few samples.

The minimum (not the mean) is used because rarefaction operates on the most constrained set, if any metric has fewer samples, that is what the process will actually work with.

---

### Step 1: Alpha-Rarefaction Curves

```
qiime diversity alpha-rarefaction
    --p-max-depth <sampling_depth>
    --p-steps 20
    --p-metrics observed_features, shannon, faith_pd
```

Generates rarefaction curves by subsampling the merged table at 20 evenly spaced depths up to `sampling_depth`. The resulting `.qzv` visualisation is used by `select_rarefaction_depth.py` in the next step to detect where diversity plateaus.

---

### Step 2: Plateau Detection: `select_rarefaction_depth.py`

This is the core decision step. The script reads the rarefaction curves and the alpha diversity TSVs from Module 1 and automatically selects the optimal rarefaction depth. Three methods are available, controlled by `--method`:


#### Threshold Selection Methods

##### `coverage` (default)

Selects the lowest depth at which a given percentage of samples (`--coverage-pct`, default 90%) reach a diversity plateau. A plateau is the point where the rarefaction curve becomes almost flat and additional sequencing adds little new diversity. The 90% coverage threshold helps keep most samples in the dataset while removing only the most poorly sequenced ones. However, this does not automatically mean that samples will be removed. The selected depth may still be low enough that all samples meet the criterion, in which case no samples are excluded.

This is the recommended method for most datasets. It follows the idea proposed by Schloss (2024): choose a depth that corrects for differences in sequencing effort without removing more samples than necessary.

##### `percentile`

Selects a sequencing depth based on a chosen percentile (`-percentile`, default 50th) of the read counts across samples. The 50th percentile corresponds to the median library size. This is a simple approach that can be used when rarefaction curves are not available or do not provide clear guidance. It is also consistent with normalization studies that recommend choosing a depth close to the median (Weiss et al., 2017).

##### `knee`

Identifies the "knee" (or elbow) in the sorted library size distribution and uses that value as the sequencing depth. The knee represents the point where the curve changes most sharply.

This method works well when the dataset has two clear groups of samples: one with low sequencing depth and another with high sequencing depth. In these cases, the knee often separates samples that should be excluded from those that should be retained.

---

#### Additional Parameters

| Parameter | Default | Description |
|---|---|---|
| `--dropout-max` | 0.10 | Maximum fraction of samples that may be dropped at the chosen depth |
| `--sampling-depth` | from `sampling_depth.txt` | Upper bound for the depth search (from Module 1) |
| `--metric` | `observed_features` | Alpha diversity metric used to evaluate plateau detection |

The script outputs:
- `rarefaction_threshold.txt`: the selected depth as a single integer
- `samples_to_keep.tsv`: metadata-format file listing samples that reached the plateau
- `sample_qc.tsv`: per-sample QC table with read counts and pass/fail status
- `report.txt`: human-readable summary of the selection process
- `rarefaction_plots.png`: merged figure with rarefaction curves, depth distribution, and retention plot

---

### Step 3: Filtering and Rarefying

Samples that did not reach the plateau are removed before rarefaction:

```
qiime feature-table filter-samples
    --m-metadata-file rarefaction_output/samples_to_keep.tsv

qiime feature-table rarefy
    --p-sampling-depth <selected_depth>
```

---

### Step 4: Final Core-Metrics on the Rarefied Table

`qiime diversity core-metrics-phylogenetic` is run again on the filtered, rarefied table at the auto-selected depth, producing the final diversity metrics that are passed downstream. Simpson is again computed separately. All outputs are exported to TSV.

---

## Outputs

### Module 1: Diversity Metrics

| Output | Path | Description |
|---|---|---|
| Rarefied table | `core_metrics_output/rarefied_table.qza` | Input to Module 2 |
| Rooted tree | `rooted-tree.qza` | Phylogenetic tree |
| Sampling depth | `sampling_depth.txt` | Auto-calculated depth integer |
| Alpha diversity TSVs | `diversity_table/{shannon,observed,faith,simpson}/alpha-diversity.tsv` | Per-sample alpha metrics |
| Beta diversity TSVs | `diversity_table/{weighted_unifrac,bray_curtis}/distance-matrix.tsv` | Pairwise distance matrices |
| Emperor plots | `core_metrics_output/*_emperor.qzv` | Interactive PCoA visualisations |

### Module 2: Rarefaction

| Output | Path | Description |
|---|---|---|
| Rarefaction threshold | `rarefaction_output/rarefaction_threshold.txt` | Selected depth |
| Rarefaction plots | `rarefaction_output/rarefaction_plots.png` | Merged diagnostic figure |
| Rarefaction curves | `rarefaction_output/rarefaction_curves.qzv` | QIIME2 interactive visualisation |
| Sample QC | `rarefaction_output/sample_qc.tsv` | Per-sample pass/fail at selected depth |
| Report | `rarefaction_output/report.txt` | Human-readable selection summary |
| Depth used | `rarefaction_depth_used.txt` | Final depth as single integer |
| Final alpha TSVs | `final_diversity/diversity_table/{shannon,observed,faith,simpson}/` | Post-rarefaction alpha metrics |
| Final beta TSVs | `final_diversity/diversity_table/{weighted_unifrac,bray_curtis}/` | Post-rarefaction beta metrics |
| Final QZA/QZV | `final_diversity/core_metrics/` | All QIIME2 artefacts |

### If samples < `min_batch_size`

| Output | Description |
|---|---|
| `rarefaction_skipped_report.png` | Styled report stating sample count, minimum required, and recommended action |

And the diversity metrics outputs of Module 1.

---

## Running the Pipeline

### Locally

```bash
cd phase2_diversity_analysis
bash run.sh
```

Docker must be running. The pipeline will pull `quay.io/qiime2/amplicon:2026.1` automatically on first run.

To resume after a failure (skipping completed steps):

```bash
nextflow run main.nf \
  --data_dir modules/module_diversity_metrics/data \
  --outdir results \
  -resume
```

### On a SLURM Cluster
# TODO

---

## Configuration Reference

All parameters are set in `nextflow.config`. Key values:

| Parameter | Default | Description |
|---|---|---|
| `params.data_dir` | `modules/module_diversity_metrics/data` | Directory containing the three input files |
| `params.outdir` | `results` | Output directory |
| `params.min_batch_size` | `20` | Minimum samples required to run rarefaction |

Process-level resources are set per process name under `process { withName: '...' }`. Adjust `cpus`, `memory`, and `time` to match your compute environment.

---

## References

Cassol, I., Ibañez, M. & Bustamante, J.P. Key features and guidelines for the application of microbial alpha diversity metrics. *Sci Rep* 15, 622 (2025). https://doi.org/10.1038/s41598-024-77864-y

Fuschi A, Merlotti A, Remondini D. Microbiome data: tell me which metrics and I will tell you which communities. *ISME Commun.* 2025;5(1):ycaf125. doi:10.1093/ismeco/ycaf125

Müller KM et al. Enhancing diversity analysis by repeatedly rarefying next generation sequencing data describing microbial communities. *Sci Rep* 11, 22302 (2021). https://doi.org/10.1038/s41598-021-01636-1

Schloss PD. Rarefaction is currently the best approach to control for uneven sequencing effort in amplicon sequence analyses. *mSphere* 9(2):e00354-23 (2024). https://doi.org/10.1128/msphere.00354-23

Weiss S et al. Normalization and microbial differential abundance strategies depend upon data characteristics. *Microbiome* 5, 27 (2017). https://doi.org/10.1186/s40168-017-0237-y

Willis AD. Rarefaction, Alpha Diversity, and Statistics. *Front Microbiol.* 2019;10:2407. https://doi.org/10.3389/fmicb.2019.02407
