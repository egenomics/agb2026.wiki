# Introduction
<p align="justify"> 
agb2026 is a bioinformatics analysis pipeline used for analyzing the V4 subfragment from the 16S rRNA gene amplicons, sequenced with paired-end or single-end Illumina. 
</p>

## Pipeline summary (to be completed)
Currently the pipeline performs the following steps:
1. Sequencing quality control (FastQC)
2. Trimming of reads (Cutadapt)
3. Sequencing quality control (FastQC)
4. Pipeline QC summaries (MultiQC)

## Origin of the data

<p align="justify">
For evaluating the functionality of this pipeline, we are using a curated subset of the American Gut Project (AGP) dataset.
The original subset contained 649 samples, and can be retrieved from Qiita using the study ID (10317) and the prep information ID (1834).

The paper related with this study is: _American Gut: an Open Platform for Citizen Science Microbiome Research_.

From the initial Qiita subset, we have selected the fecal samples that passed the filters that we defined to create a group of controls and a group of patients characterized for having an autoimmune disease. This selection of the samples can be reproduced by executing the script `cleaning_metadata.py` over the `sample_information_from_prep_1834.tsv` that is available in _modules/groupA/metadata_integration/_ folder.

* The ****control group**** was selected attending to their BMI (only 'normal' BMI was selected) and the absence of a list of diseases (see cleaning_metadata.py) and hadn't taken antibiotics in the last year.
* The ****case group**** was formed by patients suffering from a autoimmune disease and that didn't suffer from the following diseases: cancer, diabetes, fungal overgrowth, IBD, IBS, kidney disease, liver disease, sibo or C. difficile; and hadn't taken antibiotics in the past 6 months. Those diseases were selected due to their strong impact over gut microbiome. 

Finally, after applying these filters, the control group was formed by 65 samples and the case group by 16 samples.

In addition to the health-related filters used to select the samples, the variables present in the original metadata have gone over a cleaning process to only maintain those variables that could be provided in a clinical environment (e.g. collected in a hospital).
</p>

## Characteristics of the data
<p align="justify">

The data used to evaluate the pipeline is **single-end** and was generated using the **Illumina MiSeq** platform at UCSDMI (University of California San Diego). The sequencing data correspond to the V4 subfragment of the 16S rRNA gene. 

Additional experimental and technical information for this subset, including the instrument model, amplicon-related information, and run-level metadata, is available in Qiita through the file 10317_prep_1834_20210907-154515.txt  *(Prep info)*.
</p>

## References
McDonald, D., Hyde, E., Debelius, J. W., Morton, J. T., Gonzalez, A., Ackermann, G., ... & Knight, R. (2018). American Gut: an open platform for citizen science microbiome research. mSystems, 3(3), e00031-18. https://doi.org/10.1128/mSystems.00031-18