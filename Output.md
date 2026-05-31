# Output files
This document describes the output produced by the pipeline.

After execution, the pipeline creates the directories listed below within the results folder. Note that all paths are relative to the top-level directory.

**PLEASE INDICATE THE DIRECTORIES WHERE YOUR OUTPUTS ARE STORED**

## Preprocessing
### Cutadapt
**Cutadapt** trims primer sequences from sequencing reads.
* To Add: why it is necessary + folder of results

### FastQC
**FastQC** creates a report containing the quality metrics for each untrimmed raw fastq file.
* To Add: why it is necessary + folder of results

### MultiQC
**MultiQC** creates one report containing the quality metrics of all the samples in the project.
*  To Add: why it is necessary + folder of results


# Clinical Reports
**Exploratory Analysis**
- The exploratory analysis of the post-processed data involves identifying what the contents of the samples are broadly. This portion of the ouput generally informs physicians of what to expect when looking at their individual patient data. 

**Explanatory Analysis**
- The explanatory analysis reports aim to communicate relevant clinical data to physicians. The reports contain data regarding the overall population's (the population referring to the number of patients in the same batch) symptoms, relative abundance, and alpha and beta diversity metrics of patients compared to a healthy group.

#### Plots

1. Relative abundance of virulent bacteria
* * This plot identifies if a patient has a greater relative % of either Clostridioides difficile, Escherichia-Shigella, or the Enterococcus genus since they are typically associated with dysbiosis in the gut. Although this method of identification is not always clincally pathogenic, it provides the clinician with a high-level analysis of what could be causing patients discomfort. 

2. Symptom Heatmap

3. Alpha Diversity

4. Beta Diversity 
