#Taxonomic & Functional Analysis


---

## 1. Overview & Pipeline Flow
Our pipeline integrates **FastQC/MultiQC**, **DADA2**, and **PICRUSt2** using a modular Nextflow DSL2 architecture. The workflow is designed with a **Map-Reduce (Fan-In)** topology to ensure data integrity and cluster efficiency.

### The Workflow Diagram
1. **Quality Control**: Initial assessment of trimmed reads.
2. **Taxonomic Profiling (DADA2)**: 
   * Parallel denoising and error learning per sample.
   * **Convergent Merger**: Consolidating all samples into a single global matrix.
   * Taxonomic assignment using the **SILVA v138.2** database.
3. **Functional Annotation (PICRUSt2)**: Predicting metabolic pathways (MetaCyc) and gene families (KEGG/EC).

---

## 2. Input Specifications & Automation

### Automated Ingestion: `generate_samplesheet.sh`
To handle the 626 samples of the study without manual errors, we developed a helper script that:
* Scans preprocessing output directories.
* Validates file existence and integrity.
* Generates the mandatory `samplesheet.csv` automatically.

### Input Requirements:
* **Format**: Gzipped FASTQ (`.fastq.gz`).
* **Metadata**: A CSV file with `sample`, `fastq_1`, and `fastq_2` (if paired-end).
* **Audit Logic**: Our "Path Z" architecture ensures that empty or missing files are logged and skipped, allowing the rest of the pipeline to continue execution.

---

## 3. Pipeline Validation (V&D): The Map-Reduce Fix

A critical milestone in our development was fixing a **topological bug** identified during cluster testing:

* **The Problem**: Initially, the pipeline ran taxonomic assignment independently for each sample. This caused "ASV1" in Sample A to be different from "ASV1" in Sample B, making diversity analysis impossible. It also wasted ~14 hours of cluster time by loading the SILVA database 626 times.
* **The Solution**: We implemented a **Fan-In boundary** using the `.collect()` operator.
* **The Result**: 
  * All samples are now unified into a **single coordinate system**.
  * Chimera removal is performed globally for better accuracy.
  * Databases are loaded only **once**, reducing runtime to ~2 minutes.

---

## 4. Final Deliverables

The following files are the official outputs of the analysis, located in `results/groupB/`. These are the files required for downstream statistical analysis:

| File Name | Description |
| :--- | :--- |
| **`asv_table.tsv`** | Unified abundance matrix (ASVs x Samples). |
| **`rep_seqs.fasta`** | DNA sequences for every resolved ASV. |
| **`ASV_taxonomy.tsv`** | Taxonomic lineages from Kingdom to Species. |
| **`path_abun_unstrat.tsv`** | Predicted MetaCyc metabolic pathway abundances. |

---

## 5. Execution Parameters

To run this sub-workflow on the cluster, use the following parameters:

* `--input`: Path to the automated samplesheet.
* `--dada2_db`: Path to the SILVA training set.
* `--outdir`: Directory for the results.
* `-profile slurm`: Enables parallel execution via the SLURM workload manager.