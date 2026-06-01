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

```
These plots and results can be found in the results/exploratory and results/explanatory folders in the file directory. 
```
**Exploratory Analysis**
- The exploratory analysis of the post-processed data involves identifying what the contents of the samples are broadly. This portion of the ouput generally informs physicians of what to expect when looking at their individual patient data. Plots included in the exploratory analysis are The clinical co-occurrence heatmap, the demographic table, the relative % groupings of bacteria overall in the population as a heatmap, The parallel coordinates plot, the PCA plot, the tree plot and the volcano plot. Each plot is described in detail below. 

### Clinical co-occurrence heatmap
- .This script takes a patient metadata TSV and a list of 14 clinical conditions (such as IBD, diabetes, and cardiovascular disease), binarises each condition column to 1 (diagnosed) or 0 (not diagnosed), then computes a co-occurrence matrix by performing a dot product of the binary table with its transpose — producing a count of how many patients share each pair of conditions simultaneously. The result is visualised as a heatmap using seaborn, where each cell shows the raw number of patients with both conditions; the diagonal is zeroed out to remove self-comparisons, and the plot is saved to the Nextflow provided output directory. 

### Demographic table
- This script takes the patient-sample-information.tsv and generates a demographic summary table breaking down six characteristics, age, sex, BMI, diet type, exercise frequency, and antibiotic history across three groups. The overall cohort, healthy patients, and those with a condition. For each characteristic, it loops through every category value and computes the count and percentage of occurences within each group to get an overall sense of the population helping clinicians identify if any factors could be demographically related. 


### Parallel coordinates plot
- The script is meant to generate a parallel coordinates plot comparing the relative abundance of the top 15 bacterial genera between healthy and non-healthy patients. It loads the ASV table, taxonomy, and metadata, computes genus-level relative abundances, then handles the two groups differently — non-healthy patients are plotted as individual lines in red, while healthy patients are randomly shuffled and averaged into groups of 5 samples each plotted as a single blue line, reducing visual clutter from the larger healthy cohort.

### Tree plot
- This script takes a beta diversity distance matrix and patient metadata and produces a hierarchical clustering dendrogram showing how similar samples are to each other based on their microbial community composition. It first symmetrises the distance matrix by averaging it with its transpose to correct for any floating point asymmetry, then performs UPGMA hierarchical clustering method which merges the two closest samples or clusters at each step based on their average pairwise distance, building a tree from the bottom up. The resulting dendrogram is color coded at the leaf level by health status, with healthy controls labelled green and non-healthy cases in red, making it immediately visible whether healthy and sick patients cluster together or separate into distinct branches. 

### Volcano plot
- This R script identifies which bacterial taxa are statistically enriched or depleted in non-healthy patients compared to healthy controls using compositionally aware differential abundance method designed specifically for microbiome data that accounts for the fact that relative abundances are not independent of each other (ANCOM-BC2). It builds a phyloseq object combining the ASV count table, taxonomy, and metadata, then runs ANCOM-BC2 with Benjamini-Hochberg multiple testing correction, producing a log2 fold change and adjusted p-value for every taxon comparing the "Has Condition" group against the healthy baseline

### Violin plot
- This script produces a violin plot comparing the relative abundance of predefined virulent genera (Escherichia-Shigella, Enterococcus, Clostridioides) between healthy and non-healthy patients, with one subplot per detected genus. It loads the ASV table, taxonomy, and metadata, computes per-sample relative abundances, maps ASV IDs to their best available taxonomy label, then splits samples into healthy and non-healthy groups before extracting only the rows matching the virulent genera list. The data are visualized into two groups to help distinguish which could be a causal difference between the healthy and sick patient groups. 

---

**Explanatory Analysis**
- The explanatory analysis reports aim to communicate relevant clinical data to physicians. The reports contain data regarding the overall population's (the population referring to the number of patients in the same batch) symptoms, relative abundance, and alpha and beta diversity metrics of patients compared to a healthy group.

#### Plots

1. Relative abundance of virulent bacteria
- This plot identifies if a patient has a greater relative % of either Clostridioides difficile, Escherichia-Shigella, or the Enterococcus genus since they are typically associated with dysbiosis in the gut according to ![this](https://pubmed.ncbi.nlm.nih.gov/38591039/) pubmed article. Although this method of identification is not always clincally pathogenic, it provides the clinician with a high-level analysis of what could be causing patients discomfort. 

2. PCoA
This R script takes a pre-computed PCA object (saved as an .rds file from an earlier pipeline step) and metadata, and generates one PCA plot per non-healthy patient, each highlighting that individual's position within the broader healthy vs non-healthy cohort clustering. It first builds a base biplot using fviz_pca_biplot showing all samples coloured and grouped by health status with 95% confidence ellipses red using read for non-healthy and green for healthy groups, which serves as the shared background for every individual plot.


3. Alpha Diversity
- The alpha diversity script takes four alpha diversity metrics per sample coming from the calcaultions of group C, normalises them into Z-scores, compares each non-healthy patient against the healthy cohort's distribution, and saves one plot per patient showing where they fall on that distribution. The blue density curve is the healthy population distribution, and the grey curve represents a standard distribution. The red line on the graph represents the 95% confidence interval. This graph is then reused as a background for every patient to analyze how their alpha diversity comapres to the healthy population. 

4. Overview Table
- This R script generates two TSV report files per non-healthy patient. A metadata summary and a top genus abundance table. It does this by combining metadata, PCA loadings, alpha diversity Z-scores, and genus count data. For each non-healthy patient it extracts their top 5 most abundant genera, computes their relative abundance as a percentage, and flags whether each genus is among the top 10 PC1 drivers from the PCA rotation matrix which indicates whether that genus is one of the strongest contributors to the overall variance between healthy and non-healthy groups. 
