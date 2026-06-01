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
- - These plots and results can be found in the results/exploratory and results/explanatory folders in the file directory. 
**Exploratory Analysis**
- The exploratory analysis of the post-processed data involves identifying what the contents of the samples are broadly. This portion of the ouput generally informs physicians of what to expect when looking at their individual patient data. Plots included in the exploratory analysis are The clinical co-occurrence heatmap, the demographic table, the relative % groupings of bacteria overall in the population as a heatmap, The parallel coordinates plot, the PCA plot, the tree plot and the volcano plot. Each plot is described in detail below. 

### Clinical co-occurrence heatmap
- This script takes a patient metadata TSV and a list of 14 clinical conditions (such as IBD, diabetes, and cardiovascular disease), binarises each condition col…This script takes a patient metadata TSV and a list of 14 clinical conditions (such as IBD, diabetes, and cardiovascular disease), binarises each condition column to 1 (diagnosed) or 0 (not diagnosed), then computes a co-occurrence matrix by performing a dot product of the binary table with its transpose — producing a count of how many patients share each pair of conditions simultaneously. The result is visualised as a heatmap using seaborn, where each cell shows the raw number of patients with both conditions; the diagonal is zeroed out to remove self-comparisons, and the plot is saved to the Nextflow provided output directory. 

### Demographic table
- This script takes the patient-sample-information.tsv and generates a demographic summary table breaking down six characteristics — age, sex, BMI, diet type, exercise frequency, and antibiotic history across three groups. The overall cohort, healthy patients, and those with a condition. For each characteristic, it loops through every category value and computes the count and percentage of occurences within each group to get an overall sense of the population helping clinicians identify if any factors could be demographically related. 

### Relative % groupings of bacteria


### Parallel coordinates plot

### Tree plot

### Volcano plot

### Violin plot

**Explanatory Analysis**
- The explanatory analysis reports aim to communicate relevant clinical data to physicians. The reports contain data regarding the overall population's (the population referring to the number of patients in the same batch) symptoms, relative abundance, and alpha and beta diversity metrics of patients compared to a healthy group.

#### Plots

1. Relative abundance of virulent bacteria
- This plot identifies if a patient has a greater relative % of either Clostridioides difficile, Escherichia-Shigella, or the Enterococcus genus since they are typically associated with dysbiosis in the gut according to ![this](https://pubmed.ncbi.nlm.nih.gov/38591039/) pubmed article. Although this method of identification is not always clincally pathogenic, it provides the clinician with a high-level analysis of what could be causing patients discomfort. 

2. PCoA

3. Alpha Diversity
- the alpha diversity script takes four alpha diversity metrics per sample coming from the calcaultions of group C, normalises them into Z-scores, compares each non-healthy patient against the healthy cohort's distribution, and saves one plot per patient showing where they fall on that distribution. The blue density curve is the healthy population distribution, and the grey curve represents a standard distribution. The red line on the graph represents the 95% confidence interval. This graph is then reused as a background for every patient to analyze how their alpha diversity comapres to the healthy population. 

4. Overview Table
