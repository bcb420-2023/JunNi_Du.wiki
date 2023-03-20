This journal entry is for the submission of [Assignment #2 - Differential Gene expression and Preliminary ORA](https://q.utoronto.ca/courses/294979/assignments/990545?module_item_id=4287866).

# Objective
**Objective:**  
- Using the normalized expression data from Assignment 1, perform differential gene expression analysis using models from the limma or edgeR package.
- Visualize genes that are significantly differentially expressed using Volcano plots and heat maps.
- Perform thresholded over-representation analysis to highlight dominant pathways of the top set of genes in the dataset.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2023-03-11  
**Data Completed:** &nbsp;2023-03-20     
**Estimated Time:** &nbsp;&nbsp;10 hrs   
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15 hrs  

# Introduction
## Information Regarding the Dataset
The dataset that I have selected from Assignment 1 is: 
> **[GSE186950](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE186950)**: Glucocorticoids inhibit human hematopoietic stem cell differentiation toward a common ILC precursor

The dataset evaluates the effect of the presence of Dexamethasone (DEX), a glucocorticoid medication, on gene expressions of human hematopoietic stem cells. It is a relatively simple and clean dataset, with three biological entities and two groups for each: control (CTRL) and conditioned (DEX).  (6 samples in total)

In [Assignment 1](https://github.com/bcb420-2023/JunNi_Du/blob/main/a1.Rmd), we performed preliminary data cleaning and normalization, where we removed genes with low counts as well as genes without a HUGO gene symbol match, then performed TMM normalization to the data set. However, we did not export the final normalized data, or any data at all. To compensate, it is mentioned in the Assignment 2 report that the user needs to run `saveRDS(raw_fltr_matrix, 'raw_fltr_matrix.rds')` after running all code chunks in [a1.Rmd](https://github.com/bcb420-2023/JunNi_Du/blob/main/a1.Rmd), in order to obtain the raw_fltr_matrix.rds file that was directly loaded at the start of Assignment 2 (a copy of this file is uploaded to the repo to simplify this process). 

When deciding on which data to inherit over as the starting data for Assignment 2, I initially selected the normalized counts per million (CPM) data, which is what we ended off with in Assignment 1 (represented by `normalized_counts` in the following code snippet copied from A1). 

```
raw_fltr_matrix <- as.matrix(table_raw_fltr)
d <- edgeR::DGEList(counts = raw_fltr_matrix, group = groups)

# calculate normalization factor
d <- calcNormFactors(d)

# get the normalized data
normalized_counts <- cpm(d)
```

However, after starting to build the differential expression models using functions from the edgeR package, I realized that a DGEList object is needed. As far as I know, there isn't a way to reverse a table of CPM values back to a DGEList, so the optimal choice here is to instead load the filtered counts, represented by `raw_fltr_matrix` in the above code snippet, and re-run the TMM normalization in Assignment 2. This decision has been proven to have provided a lot of convenience and flexibility for later analyses.

# Procedure

## Differential Gene Expression

### Global Heatmap

My initial implementation of the global heat map that contains every gene in the dataset looks like this: 

![global_heatmap_draft](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A2/global_heatmap_draft.png)

The column-wise dendrogram nicely displayed the clustering between my six samples. However, the row-wise dendrogram was a mess simply due to the massive amount of genes in the data set, even after filtering. There are some observable distinctions between the gene expression patterns in those belonging to the control group vs. the conditioned (DEX) group, however, I wish to quantify this distinction. After going through the [manual page for the Heatmap function](https://www.rdocumentation.org/packages/ComplexHeatmap/versions/1.10.2/topics/Heatmap), I found the `km` parameter, which performs k-means clustering on rows that essentially partitions the heatmaps into a few chunks of rows where each row belongs to the cluster with the nearest mean. After playing with a few different inputs of `km`, I decided on using `km=3` since it shows the most amount of distinction without breaking the heatmap into too many row clusters:

![global_heatmap_km3](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A2/global_heatmap_km3.png)

### Note on AF29

An interesting point that has occurred from the heat map, as well as the MDS plot and the CPM distribution curves in Assignment 1, is that out of the three biological entities (AF25, AF26, AF29), AF29 seems to have a more distinct gene expression profile compared to the other two. The authors didn't specify the reason behind this, so it is possible that the difference is simply due to innate biological variabilities. 

## Model Design

I've decided to build two models, then select one for the over-representation analysis:
1. **treatment-only model:** this model only considers whether a sample falls in the control or the conditioned group, and treats all samples belonging to a group as the same. This is the original design of the data set. Since we're only measuring one factor (treatment), the exact test model from edgeR is used per the suggestions in Lecture 6. [2]

2. **treatment+sample model:** As mentioned above, there does exist some variability among the three biological samples. Therefore, it may not be wise to simply treat them the same. Thus, I created a more complicated model accounting for both treatment and sample variability, using the Quasi-Likelihood Model from the edgeR package.

## Decision on the model to use for ORA
There are a few reasons why I've decided to use the simpler treatment-only model for ORA:
1. Although the treatment+sample model returned a lot more genes (2945 vs. 1658) that passed the FDR threshold, the simpler treatment-only sample still has a substantial amount of genes which is enough for ORA. Too many genes may introduce noise (e.g. irrelevant pathways) which is unwanted.
2. From the heat map, the set of genes returned in the treatment-only sample shows a clearer distinction between the CTRL and DEX group. This is desired since we want to extract genes that are substantially up-regulated in one group but down-regulated in the other group.
3. Sample variability is much more subtle (given that they weren't considered in the paper) than treatment conditions. Therefore, including this variable may simply worsen our model. 

Therefore, I decided to use the treatment-only model for enrichment analysis. 

## Thresholded Over-Representation Analysis

When selecting which annotation data source to use for ORA, I initially only selected GO Biological Pathway. However, I recalled in the [G:Profiler homework](https://github.com/bcb420-2023/JunNi_Du/wiki/Journal-Entry-%236:-(HW)-G:Profiler) that there could be some variations in the top results returned from each data source, either due to biases or the innate differences between the sources. Therefore, I decided to use all four biological pathways that are available on g:profiler (GO Biological Pathway (GO:BP), Kyoto Encyclopedia of Genes and Genomes (KEGG), Reactome (REAC), and Wikipathways (WK)) and extract the top two terms (smallest p-values) from each data source in order to obtain a majority consensus. This approach has been proven to be beneficial in the final result:

<body>
<!--StartFragment-->

data_source | top_terms_whole | p_val_whole | top_terms_up-reg | p_val_up-reg | top_terms_down-reg | p_val_down-reg
-- | -- | -- | -- | -- | -- | --
GO:BP | immune system process | 9.87e-28 | inflammatory response | 1.29e-08 | signaling | 1.20e-22
GO:BP | signaling | 2.93e-22 | cell migration | 3.19e-07 | cell communication | 2.30e-22
KEGG | Hematopoietic cell lineage | 1.65e-05 | Metabolic pathways | 1.33e-05 | Hematopoietic cell lineage | 2.06e-07
KEGG | Asthma | 1.14e-04 | Amino sugar and nucleotide sugar metabolism | 2.39e-02 | Asthma | 3.66e-05
REAC | Immune System | 7.35e-15 | Neutrophil degranulation | 7.40e-25 | Cytokine Signaling in Immune system | 7.25e-08
REAC | Neutrophil degranulation | 6.70e-09 | Innate Immune System | 1.35e-15 | Signal Transduction | 6.76e-06
WP | Pathogenesis of SARS-CoV-2 mediated by nsp9-nsp10 complex | 4.21e-03 | Nuclear receptors meta-pathway | 3.99e-04 | Pathogenesis of SARS-CoV-2 mediated by nsp9-nsp10 complex | 2.88e-04
WP | Nuclear receptors meta-pathway | 2.34e-02 | Glucocorticoid receptor pathway | 2.91e-03 | T-cell receptor signaling pathway | 4.96e-03

<!--EndFragment-->
</body>

Notice that Wikipathways returned "Pathogenesis of SARS-CoV-2 mediated by nsp9-nsp10 complex" as the top hit for the down-regulated genes and all significantly differentially expressed genes. Glucocorticoids do have some involvement in viral replication due to their immunosuppressive properties and are often used as a medication for viral infection patients. However, the data set and the original paper are unrelated to SARS-Cov-2. If I only used Wikipathways for my enrichment analysis, I would have arrived at some off-point conclusions. However, if I were to holistically see all outputs from the four sources, I could see that GC are primarily involved in the immune system and the signalling pathways of several immune cells (e.g. T-cells, neutrophils, and some classes of innate lymphoid cells (as indicated by cytokine production).)

### Note on Manhattan Plot
`gprofiler2::gostplot()` provides the option to create interactive Manhattan plots for the g:Profiler outputs. However, it is returned as a [plotly](https://plotly.com/r/) object, and I had issues with adding a title to the plot. I ended up doing a workaround where the title is directly typed in the .Rmd file as bold text, and the code to generate the plot is hidden (with `echo=FALSE`) so that it does not get in the way between the figure title and figure. 

# Result

The .Rmd file of the A2 report can be found [here](https://github.com/bcb420-2023/JunNi_Du/blob/main/A2_JunNi_Du.Rmd).

The report can be compiled via the following code snippet using Docker:
```
docker run --rm -it -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A2_JunNi_Du.Rmd',output_file='/home/rstudio/projects/A2_JunNi_Du.html')" > processing_output_filename
```

# Conclusion

The differential expression analysis and over-representation enrichment analysis show that the presence of glucocorticoid (dexamethasone) has a significant effect on many of the immune system pathways. It downregulates the production and signalling of certain immune cells, such as T-cells, neutrophils, and innate lymphoid cells, while upregulating certain metabolic pathways, such as lipolysis and gluconeogenesis. All of these directly or indirectly support the findings in our enrichment analysis, which affirms that the analyses are accurate and the dataset is of high quality that can be used for further analyses.

# Reference
> [1] Heatmap: Constructor method for Heatmap class. RDocumentation. [https://www.rdocumentation.org/packages/ComplexHeatmap/versions/1.10.2/topics/Heatmap](https://www.rdocumentation.org/packages/ComplexHeatmap/versions/1.10.2/topics/Heatmap)  
> [2] Ruth I. [Lecture 6 - differential expression](https://q.utoronto.ca/courses/294979/files/24035541?module_item_id=4287845). 2022.

> For a complete list of references used in the report, see the Reference section of the [html report](https://github.com/bcb420-2023/JunNi_Du/blob/main/A2_JunNi_Du.html) or the [BibTeX file](https://github.com/bcb420-2023/JunNi_Du/blob/main/misc/a2.bib).