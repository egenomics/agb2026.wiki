## FastQC module
**Description**: FastQC gives general quality metrics about the reads. It provides information about the quality score distribution across the reads, the per base sequence content (%A/C/G/T). It provides information about adapter contamination and other over-represented sequences. 

**Input**:
* FastQ files: 1 for single-end and 2 for paired-end data, for each sample. The files can be provided through the path present in a Sample Sheet

**Output**:
* `.html` FastQC report.
* `.zip` FastQC report.

## Cutadapt module
**Description**: Cutadapt is a trimming tool for sequenced reads. Its function is remove adapters, primers and regions that are not necessary for the analysis of fastq files. 

**Input**:
* `.fastq.gz` FASTQ files (single-end or paired-end)

**Output**:
* `.trim.fastq.gz` FASTQ trimmed files
* `.log` log statistical files
 
## MultiQC module
**Description**: MultiQC gives general quality metrics about the reads and it provides a single report integration the information of several samples. It provides information about the quality score distribution across the reads, the per base sequence content (%A/C/G/T). It provides information about adapter contamination and other over-represented sequences. 

**Input**: this module accepts different types of files (path) that are the result of different bioinformatic tools.
* FastQC: `.html` and `.zip`  files
* Cutadapt: log files

**Output**:
* `.html` MultiQC report.
* `.zip` MultiQC report.

## Cleaning MultiQC output
**Description**: extracts 4 key sequencing parameters (read length,deduplication percentage, %GC and quality score status) from a MultiQC report and saves them into a structured `.tsv` file. 

This evaluation is executed by the `a_clean_multiqc.py` script, with thresholds adapted specifically to the characteristics of the 16S rRNA gene V4 region.

The criteria applied to evaluate a sample are the following:

* **Read length**: 120-320 bp (optimal for V4 amplicon size).
* **Deduplication percentage**: 80-95%.
* **%GC content**: 40-60%.
* **Quality Score**: Only samples marked as 'pass' by the FastQC report are accepted.

## Generate new Sample Sheet
**Description**: updates the Sample Sheet by executing the `generate_sample_sheet_B.py` script.

This step filters the cohort, ensuring only the SRA samples that successfully passed the MultiQC quality filters are included in the downstream analysis. The output is a clean `.csv` file mapping each valid `sample_id` to its corresponding `directory` path.