## FastQC 
**Description**: FastQC gives general quality metrics about the reads. It provides information about the quality score distribution across the reads, the per base sequence content (%A/C/G/T). It provides information about adapter contamination and other over-represented sequences. 

**Input**:
* FastQ files: 1 for single-end and 2 for paired-end data, for each sample.

**Output**:
* `.html` FastQC report.
* `.zip` FastQC report.

## Cutadapt
**Description**: Cutadapt is a trimming tool for sequenced reads. Its function is remove adapters, primers and regions that are not necessary for the analysis of fastq files. 

**Input**:
* `.fastq.gz` FASTQ files (single-end or paired-end)

**Output**:
* `.trim.fastq.gz` FASTQ trimmed files
* `.log` log statistical files
 
## MultiQC