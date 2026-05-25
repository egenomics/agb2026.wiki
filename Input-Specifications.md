## Input specifications
The input data can be passed to the pipeline using the parameters: 
And the necessary input types are the following: 
1. Sample sheet using `--input samplesheet.csv`: Sample sheet tab-separated, that indicates path to each samples's fastq files.
2. Metadata input using `----metadata patients_sample_information.tsv`: File containing the sample's metadata.

### Sample sheet input
The Sample sheet may be provided to the pipeline by indicating the path to the folder that contains it.
The Sample sheet provided to the pipeline must fulfill these requirements:
* File extension: `.csv`
* It needs these columns: `sample` (SRA ID), `fastq_1` (path to fastq file), `fastq_2` (path to fastq file).

### Metadata input
The metadata file may be provided to the pipeline by indicating the path to the folder that contains them. 
* File extension: `.tsv`
* It needs these columns: `sra_id`, `healthy`.

### FastQ input
* It is provided to the pipeline through the path indicated in the sample sheet.
* FastQ file names must follow a specific extension pattern, similar to: /*`.fastq.gz`
* Files names must be unique.