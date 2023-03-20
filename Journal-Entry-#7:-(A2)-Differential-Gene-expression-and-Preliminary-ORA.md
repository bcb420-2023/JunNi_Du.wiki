This journal entry is for the submission of [Assignment #2 - Differential Gene expression and Preliminary ORA](https://q.utoronto.ca/courses/294979/assignments/990545?module_item_id=4287866).

# Objective
**Objective:**  
- using the normalized expression data from Assignment 1, rank your genes according to differential expression.
- Perform thresholded over-representation analysis to highlight dominant themes of the top set of genes in the dataset

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2023-03-11  
**Data Completed:** &nbsp;2023-03-20     
**Estimated Time:** &nbsp;&nbsp;10 hrs   
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;15 hrs  

# Introduction
## Information Regarding the Dataset
The dataset that I have selected from Assignment 1 is: 
> **[GSE186950](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE186950)**: Glucocorticoids inhibit human hematopoietic stem cell differentiation toward a common ILC precursor

It is a relatively simple and clean dataset, with 6 samples and 2 groups: control (CTRL) and conditioned (DEX).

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

# Result


# Conclusion


# Reference
