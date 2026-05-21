# Group C - Validation Datasets

## Primary Dataset: BEI Mock Communities (PRJEB10949)

**Source:** Lluch et al. 2015, PLoS ONE  
**DOI:** https://doi.org/10.1371/journal.pone.0142334  
**ENA:** https://www.ebi.ac.uk/ena/browser/view/PRJEB10949

16S V3-V4 paired-end Illumina MiSeq sequencing of two BEI mock communities
(even and staggered) and water blank negative controls. Composition of all
20 species is published in Supplementary Table S1 of the paper, which serves
as ground truth for benchmarking.

Ground truth file is committed to the repo at:
`data/ground_truth/ground_truth_PRJEB10949.tsv`

**Note:** *Deinococcus radiodurans* cannot be amplified by the primers used
in this study - 0% detection for this species is expected and is not a
pipeline error.

---

## How to Download

### 1. Go to ENA

```
https://www.ebi.ac.uk/ena/browser/view/PRJEB10949
```

### 2. Select the runs

Click **Show Column Selection** and enable:
`fastq_ftp`, `run_accession`, `sample_alias`, `read_count`

Select the following 13 run accessions using the checkboxes:

**Even mock community (3 runs):**
```
ERR1049996
ERR1049997
ERR1049998
```

**Staggered mock community (3 runs):**
```
ERR1049999
ERR1050000
ERR1050001
```

**H2O negative controls (7 runs):**
```
ERR1049992
ERR1049993
ERR1049994
ERR1049995
ERR1049938
ERR1049939
ERR1049940
```

### 3. Get the download script

Click **"Get download script"**, save the file as `download_PRJEB10949.sh`

### 4. Run it

```bash
bash download_PRJEB10949.sh
```

Each sample produces two files (`_1.fastq.gz` and `_2.fastq.gz` - forward
and reverse reads). 13 samples = 26 files total.

### 5. Organise

```
data/
├── mock_benchmarking/
│   ├── ERR1049996_1.fastq.gz
│   ├── ERR1049996_2.fastq.gz
│   └── ... (even + staggered mock runs)
├── negative_controls/
│   ├── ERR1049992_1.fastq.gz
│   ├── ERR1049992_2.fastq.gz
│   └── ... (H2O control runs)
└── ground_truth/
    └── ground_truth_PRJEB10949.tsv
```

Raw FASTQ files are stored on the cluster only, not in this repository.  
Cluster path: *(to be updated)*