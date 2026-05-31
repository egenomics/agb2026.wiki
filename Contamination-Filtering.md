# Contamination Filtering

Contamination filtering reduces false-positive detections caused by laboratory or reagent contamination ("kit-ome") that can be introduced during DNA extraction and library preparation. The filtering is applied in two independent steps, each targeting a different source of contamination. ASVs are never removed, but they are annotated with a `Contamination_Flag` column so that downstream analyses can handle them appropriately.

---

## Filtering Methodology

### 1. Prevalence-Based Filtering (Decontam)
The first filtering step uses the `decontam` R package to identify environmental and reagent contaminants. We use the **prevalence** method, which compares the presence/absence of each ASV across true samples versus negative controls (blanks). 

ASVs that are more prevalent in negative controls than in true biological samples are flagged as contaminants. The probability threshold is set to `0.1`.

### 2. Taxonomic Anomaly Detection (Kraken 2)
The second step relies on Kraken 2 to scan the representative sequences (`rep_seqs.fasta`) for biological anomalies that do not belong in a standard 16S bacterial dataset, but frequently appear as artifacts. We specifically target two known contaminant:
* **Host DNA (*Homo sapiens*):** Human DNA is a common contaminant in microbiome studies, originating either from the host or from researchers during sample handling and library preparation.
* **Reagent Artifacts (*Thermus aquaticus*):** This bacterium is the biological source of Taq polymerase used in PCR amplification. Residual *T. aquaticus* DNA frequently contaminates commercial PCR kits and can be mistakenly amplified and sequenced as a false positive.

> **Kraken 2 Database Limitation:** While other common biological contaminants exist, our `alien_taxa` list is strictly limited to these two species. Several other potential artifact taxa were initially considered for filtering, but they were removed from the script because they are not present in the specific Kraken 2 database used by our cluster environment, making their detection impossible.

### 3. Flagging System
Instead of silently dropping data, the module appends a `Contamination_Flag` to the final output tables. 

| Flag | Description |
|---|---|
| `Passed` | ASV passed all checks and is presumed to be true biological signal |
| `Flagged_Kitome` | ASV was identified as a contaminant by `decontam` (high prevalence in blanks) |
| `Flagged_Alien` | ASV was classified by Kraken 2 as an expected biological anomaly |
| `Flagged_Both` | ASV failed both the prevalence check and the anomaly check |

---

## Implementation

The filtering is orchestrated via Nextflow (`contamination.nf`) and executed by the R script `bin/contamination_filtering.R`. 

It takes as input:

| Input | Description |
|---|---|
| `asv_table.tsv` | ASV count table from Group B's pipeline |
| `ASV_taxonomy.tsv` | Taxonomy table from Group B's pipeline |
| `rep_seqs.fasta` | Representative sequences from Group B's pipeline |
| `sample-metadata.tsv` | Metadata containing the `healthy` column for blank identification |

The module then produces a validation summary image (`contamination_summary.png`). This visual report displays the group averages for patient samples and explicitly highlights any high-contamination samples that exceed the `15.0%` contamination threshold.


## Validation 

To ensure the `decontam` step correctly identifies background noise without indiscriminately flagging true biological signal, the module was validated against the **PRJEB10949** mock communities and water blanks using `modules/groupC/phase1_system_validation/decontam_validation.R`.

> **Note:** *Deinococcus radiodurans* is explicitly excluded from the expected ground truth in this validation step, as it cannot be amplified by the V3-V4 primers used in the original study.

### Summary Statistics
The validation script cross-references the flagged and passed ASVs with the ground truth dataset, generating a final `decontam_validation.tsv` report that contains:

| Metric | Description |
|---|---|
| **Ground truth genera (excl. Deinococcus)** | Total expected baseline mock community composition[cite: 2]. |
| **Ground truth genera correctly passed** | ASVs matching ground truth genera that safely bypassed the filter[cite: 2]. |
| **Non-ground-truth ASVs correctly flagged** | Contaminant ASVs correctly caught by the filter[cite: 2]. |
| **Ground truth genera incorrectly flagged (FALSE POSITIVES)** | True ground truth genera incorrectly flagged as contaminants. |

### Interpretation of Results

The prevalence-based filtering step demonstrates extremely high specificity and successfully cleans the dataset without harming the underlying biological signal.

* **Successful Contaminant Removal:** The filter correctly caught 8 non-ground-truth ASVs. These represent classic environmental and laboratory contaminants introduced during sequencing or handling, such as *Aquabacterium*, *Brucella*, *Burkholderia*, *Flavobacterium*, *Roseateles*, *Stenotrophomonas*, and *Undibacterium*.
* **Preservation of Biological Signal:** The pipeline safely passed 21 ASVs that properly matched the 19 expected baseline ground truth genera for the mock community.
* **False Positives:** Only a single false positive occurred (ASV16, identified as *Pseudomonas*). This is a well-documented and expected artifact in mock community benchmarking: *Pseudomonas* is notoriously both a true, intended member of the BEI mock community *and* a highly abundant, ubiquitous environmental contaminant found in laboratory water lines and PCR reagents. Because of its high abundance in the negative controls, `decontam` correctly flagged it under the prevalence logic, even though it was technically part of the mock ground truth.

Full validation records can be found in `modules/groupC/phase1_system_validation/results/validation_outputs/`.

---

## References

* Davis NM, Proctor DM, Holmes SP, Relman DA, Callahan BJ. *Simple statistical identification and removal of contaminant sequences in marker-gene and metagenomics data*. Microbiome. 2018;6(1):226. https://doi.org/10.1186/s40168-018-0605-2
* Wood DE, Lu J, Langmead B. *Improved metagenomic analysis with Kraken 2*. Genome Biology. 2019;20:257. https://doi.org/10.1186/s13059-019-1891-0