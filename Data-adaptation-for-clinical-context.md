# Acquisition and Preparation

<p align="justify"> 
Since the original dataset was retrieved from public repositories (Qiita and NCBI), an adaptation process was required to transform the data into a format resembling the information expected in a hospital setting. The objective of this stage was to generate two inputs for the pipeline: 

* Clinically relevant metadata associated with each sample implemented in:
  *  `pre_nextflow/groupA/metadata_obtain_clean/cleaning_metadata.py` 
  *  `pre_nextflow/groupA/metadata_obtain_clean/retrieve_sra.py`

* Sequencing files in FASTQ format implemented in: 
  * `pre_nextflow/groupA/fastq_obtain_clean/download_sra.sh`
  * `pre_nextflow/groupA/fastq_obtain_clean/fasterq_dump.sh`


</p>

The process consisted of several steps described below:

## Metadata cleaning and adaptation

<p align="justify"> 

**Description**: this script processes the raw metadata file exported from the Qiita platform (Analysis ID: 1834, Study ID: 10317) and transforms it into a clinically meaningful subset suitable for use as pipeline input. 

The script is divided in two main steps:
* **Column subsetting**: Using the AGP data dictionary, columns are filtered to retain only those that could realistically be collected in a clinical setting (e.g., age, sex, BMI, dietary habits, antibiotic history, and diagnosed medical conditions). The resulting file represents what a clinician might record about a patient at a hospital.

* **Metadata cleaning and sample splitting**: The retained columns are further cleaned by removing columns with excessive missing or invalid values (>20%) and constant columns. Samples are then split into groups:

  * **Cases**: individuals diagnosed with an autoimmune disease by a medical professional, without other gut-related comorbidities and without recent antibiotic use.

  * **Controls**: individuals with a BMI within the healthy range, no diagnosed condition across all diseases columns and without recent antibiotic use.

A `healthy` label column (`yes`/`no`) is added and the two groups are merged into a single output file.

**Input**:

* `pre_nextflow/groupA/metadata_obtain_clean/sample_information_from_prep_1834.tsv` Raw metadata export from Qiita.

**Output**:
* `raw_metadata_1834.tsv` Intermediate file with only clinically relevant columns selected.
* `pre_nextflow/groupA/metadata_obtain_clean/sample_information_cleaned_1834.tsv` Final cleaned metadata with case/control labels, used as pipeline input.
* `pre_nextflow/groupA/metadata_obtain_clean/dropped_columns_summary_1834.tsv` Summary of columns removed and the reason for removal.

</p>

## SRA accession retrieval

<p align="justify">

**Description**: Resolves NCBI SRA accession numbers from the sample names present in the cleaned metadata file. Each sample name ID is used as a string query against the NCBI SRA database via `esearch` and `efetch`. The resulting SRA run accession is prepended to the metadata as a new `sample-id` column.

Samples that cannot be resolved are flagged as `NA`, reported to the user, logged to a separate file, and removed from the output. A short pause between queries is enforced to avoid overloading NCBI servers.

**Input**:
* `pre_nextflow/groupA/metadata_obtain_clean/sample_information_cleaned_1834.tsv` Cleaned metadata file.

**Output**:
* `<input>_clean.tsv` Metadata file with sample-id prepended at the first column.
* `<output>_failed_samples.txt` List of sample names IDs that could not be resolved (only created if failures exist).

**Usage**: `bash retrieve_sra.sh -i sample_information_cleaned_1834.tsv [-o output_file.tsv]`

**Dependencies**: `entrez-direct` (available via `bioconda`)

</p>

## Sequencing data acquisition

<p align="justify">

**Description**: Downloads raw `.sra` files from NCBI using `prefetch` for each sample listed in the metadata. The script dynamically locates the `sample-id` column in the TSV, iterates over each accession, and downloads it to a temporary subdirectory. Upon success, each `.sra` file is moved to an output directory and the temporary subfolder is removed. Failed downloads are reported per sample without interrupting the overall run.

**Input**:
* sample sheet `.tsv` (`-s`) Metadata file with a `sample-id` column containing SRA run accessions.
* output directory (`-o`) Destination folder for downloaded `.sra` files.

**Output**:
* `<OUTPUT_DIR>/<sample_id>.sra` One `.sra` file per sample, flat structure.

**Usage**: `bash download_sra.sh -s metadata_clean.tsv -o /path/to/sra_output`

**Dependencies**: `sra-tools` (available via `bioconda`)

</p>

## FASTQ generation and preparation

<p align="justify">

**Description**: Converts downloaded `.sra` files into FASTQ format using `fasterq-dump`. The script reads sample accessions from the `sample-id` column of the metadata TSV, locates the corresponding `.sra` file in the input directory, and runs `fasterq-dump` with the `--split-3` flag. This flag automatically handles both single-end (SE) and paired-end (PE) library layouts: SE data produces one file, PE data produces two files (`_1.fastq` and `_2.fastq`). Samples whose `.sra` file is not found are skipped with a warning.

**Input**:
* Input directory (`-i`) Directory containing `.sra` files (output of `download_sra.sh`).
* Output directory (`-o`) Base output directory for FASTQ files.
* Sample sheet `.tsv` (`-s`) Metadata file with a `sample-id` column.

**Output**: 
* `<OUTPUT_DIR>/inter_data/seqs/splitted/` FASTQ files per sample.

**Usage**: `bash fasterq_dump.sh -i /path/to/sra_files -o /path/to/output -s metadata_clean.tsv`

**Dependencies**: `sra-tools` (available via `bioconda`, same environment as `download_sra.sh`)

</p>