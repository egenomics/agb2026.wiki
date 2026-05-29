## FastQC 
**Description**: FastQC gives general quality metrics about the reads. It provides information about the quality score distribution across the reads, the per base sequence content (%A/C/G/T). It provides information about adapter contamination and other over-represented sequences. 

**Input**:
* FastQ files: 1 for single-end and 2 for paired-end data, for each sample. The files can be provided through the path present in a Sample Sheet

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
**Description**: MultiQC gives general quality metrics about the reads and it provides a single report integration the information of several samples. It provides information about the quality score distribution across the reads, the per base sequence content (%A/C/G/T). It provides information about adapter contamination and other over-represented sequences. 

**Input**: this module accepts different types of files (path) that are the result of different bioinformatic tools.
* FastQC: `.html` and `.zip`  files
* Cutadapt: log files

**Output**:
* `.html` MultiQC report.
* `.zip` MultiQC report.