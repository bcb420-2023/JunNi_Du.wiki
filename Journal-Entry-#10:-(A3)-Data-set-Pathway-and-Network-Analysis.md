# Objective
**Objective:**  
- Perform non-thresholded enrichment analysis using GSEA to highlight dominant pathways.
- Visualize pathway network using Cytoscape and the Enrichment map pipeline.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-04-01  
**Data Completed:** &nbsp; 2023-04-03  
**Estimated Time:** &nbsp;&nbsp; 10 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 10 hrs  

# Introduction
## Information Regarding the Dataset
The dataset that I have selected from Assignment 1 is: 
> **[GSE186950](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE186950)**: Glucocorticoids inhibit human hematopoietic stem cell differentiation toward a common ILC precursor

The dataset evaluates the effect of the presence of Dexamethasone (DEX), a glucocorticoid medication, on gene expressions of human hematopoietic stem cells. It is a relatively simple and clean dataset, with three biological entities and two groups for each: control (CTRL) and conditioned (DEX).  (6 samples in total)


# Procedure

## GSEA

# Result

The .Rmd file of the A3 report can be found [here](https://github.com/bcb420-2023/JunNi_Du/blob/main/A3_JunNi_Du.Rmd).

The report can be compiled via the following code snippet using Docker:
```
docker run --rm -it -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A3_JunNi_Du.Rmd',output_file='/home/rstudio/projects/A3_JunNi_Du.html')" > processing_output_filename
```

# Conclusion


# Reference
> 

> For a complete list of references used in the report, see the Reference section of the [html report](https://github.com/bcb420-2023/JunNi_Du/blob/main/A3_JunNi_Du.html) or the [BibTeX file](https://github.com/bcb420-2023/JunNi_Du/blob/main/misc/a3.bib).