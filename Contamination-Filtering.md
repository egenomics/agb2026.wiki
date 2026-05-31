# Contamination Filtering

Contamination filtering reduces false-positive detections caused by laboratory or reagent contamination ("kit-ome") that can be introduced during DNA extraction and library preparation. The filtering is applied in two independent steps, each targeting a different source of contamination. ASVs are never removed, but they are annotated with a `Contamination_Flag` column so that downstream analyses can handle them appropriately.

---

## Filtering Methodology

### 1. Prevalence-Based Filtering (Decontam)
The first filtering step uses the `decontam` R package to identify environmental and reagent contaminants. We use the **prevalence** method, which compares the presence/absence of each ASV across true samples versus negative controls (blanks). 

ASVs that are more prevalent in negative controls than in true biological samples are flagged as contaminants. The probability threshold is set to `0.1`.

### 2. Taxonomic Anomaly Detection (Kraken 2)
The second step relies on Kraken 2 to scan the representative sequences (`rep_seqs.fasta`) for biological anomalies that do not belong in a standard 16S bacterial dataset, but frequently appear as artifacts. We specifically target two known offenders:
* **Host DNA (*Homo sapiens*):** Human DNA is a ubiquitous contaminant in microbiome studies, originating either from the host (e.g., in clinical tissue/feces samples) or from researchers during sample handling and library preparation[cite: 1].
* **Reagent Artifacts (*Thermus aquaticus*):** This bacterium is the biological source of Taq polymerase used in PCR amplification. Residual *T. aquaticus* DNA frequently contaminates commercial PCR kits and can be mistakenly amplified and sequenced as a false positive[cite: 1].

> **Kraken 2 Database Limitation:** While other biological contaminants exist, our `alien_taxa` list is strictly limited to these two species. Several other potential artifact taxa were initially considered for filtering, but they were removed from the script because they are not present in the specific custom Kraken 2 database utilized by our cluster environment, making their detection impossible.

### 3. Flagging System
Instead of silently dropping data, the module appends a `Contamination_Flag` to the final output tables[cite: 1]. 

| Flag | Description |
|---|---|
| `Passed` | ASV passed all checks and is presumed to be true biological signal[cite: 1]. |
| `Flagged_Kitome` | ASV was identified as a contaminant by `decontam` (high prevalence in blanks)[cite: 1]. |
| `Flagged_Alien` | ASV was classified by Kraken 2 as an expected biological anomaly[cite: 1]. |
| `Flagged_Both` | ASV failed both the prevalence check and the anomaly check[cite: 1]. |

---

## Implementation

The filtering is orchestrated via Nextflow (`contamination.nf`) and executed by the R script `contamination_filtering_3.R`[cite: 1, 3]. 

It takes as input:

| Input | Description |
|---|---|
| `asv_table.tsv` | ASV count table from Group B's pipeline[cite: 3] |
| `ASV_taxonomy.tsv` | Taxonomy table from Group B's pipeline[cite: 3] |
| `rep_seqs.fasta` | Representative sequences from Group B's pipeline[cite: 3] |
| `sample-metadata.tsv` | Metadata containing the `healthy` column for blank identification[cite: 1] |

The module then produces a validation summary image (`contamination_summary.png`)[cite: 3]. This visual report displays the group averages for patient samples and explicitly highlights any high-contamination samples that exceed the `15.0%` contamination threshold[cite: 1].

**To run the module in isolation during testing:**

    nextflow run test_runner.nf \
        --kraken2_db /data/upfagb/u269238/kraken2_db \
        -profile singularity \
        -c bind.config

---

## Validation Results

To ensure the `decontam` step correctly identifies background noise without indiscriminately flagging true biological signal, the module was validated against the **PRJEB10949** mock communities and water blanks using `decontam_validation.R`[cite: 2].

> **Note:** *Deinococcus radiodurans* is explicitly excluded from the expected ground truth in this validation step, as it cannot be amplified by the V3-V4 primers used in the original study[cite: 2].

### Summary Statistics
The validation script cross-references the flagged and passed ASVs with the ground truth dataset, generating a final `decontam_validation.tsv` report that contains[cite: 2]:

| Metric | Description |
|---|---|
| **Ground truth genera (excl. Deinococcus)** | Total expected baseline mock community composition[cite: 2]. |
| **Ground truth genera correctly passed** | ASVs matching ground truth genera that safely bypassed the filter[cite: 2]. |
| **Non-ground-truth ASVs correctly flagged** | Contaminant ASVs correctly caught by the filter[cite: 2]. |
| **Ground truth genera incorrectly flagged (FALSE POSITIVES)** | True ground truth genera incorrectly flagged as contaminants[cite: 2]. |

Full validation records can be found in `results/validation_outputs/decontam_validation.tsv`[cite: 2].

---

## References

* Davis NM, Proctor DM, Holmes SP, Relman DA, Callahan BJ. *Simple statistical identification and removal of contaminant sequences in marker-gene and metagenomics data*. Microbiome. 2018;6(1):226. https://doi.org/10.1186/s40168-018-0605-2
* Wood DE, Lu J, Langmead B. *Improved metagenomic analysis with Kraken 2*. Genome Biology. 2019;20:257. https://doi.org/10.1186/s13059-019-1891-0