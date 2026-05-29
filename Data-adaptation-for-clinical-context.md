# Acquisition and Preparation

<p align="justify"> 
Since the original dataset was retrieved from public repositories (Qiita and NCBI), an adaptation process was required to transform the data into a format resembling the information expected in a hospital setting. The objective of this stage was to generate two inputs for the pipeline: 

* Clinically relevant metadata associated with each sample implemented in:
  *  pre_nextflow/groupA/metadata_obtain_clean/cleaning_metadata.py 
  *  pre_nextflow/groupA/metadata_obtain_clean/retrieve_sra.py

* Sequencing files in FASTQ format implemented in: 
  * pre_nextflow/groupA/fastq_obtain_clean/download_sra.sh
  * pre_nextflow/groupA/fastq_obtain_clean/fasterq_dump.sh


</p>

The process consisted of several steps described here:

## Metadata cleaning and adaptation

## SRA accession retrieval

## Sequencing data acquisition

## FASTQ generation and preparation