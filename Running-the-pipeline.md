# How to run the pipeline?

The typical command for running the pipeline is:

## Input specifications
The input data can be passed to the pipeline using the parameters: (to fill)
And the necessary input types are the following: 
1. Sample sheet using `--argument`: Sample sheet tab-separated.
2. FASTQ input using `--argument`: Folder containing zipped FastQ files.

### Sample sheet input
The Sample sheet may 
The Sample sheet provided to the pipeline must fulfill these requirements:
* File extension: `.tsv`
* Specify if there is any column that MUST be in the file

### FastQ input
FastQ files may be provided to the pipeline by indicating the path to the folder that contains them. 
* FastQ file names must follow a specific pattern, similar to: /*.fastq.gz
* Files names must be unique
* The extension of the files must be `.fastq.gz`