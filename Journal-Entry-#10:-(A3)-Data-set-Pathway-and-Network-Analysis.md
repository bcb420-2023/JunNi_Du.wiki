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
I first attempted to run GSEA in R, following the instructions [here](https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html). As well as an [online tutorial](https://bioinformatics-core-shared-training.github.io/cruk-summer-school-2018/RNASeq2018/html/06_Gene_set_testing.nb.html#fgsea) on using the `fgsea` package. It was a lot more complicated than I expect. After sorting out the pathways to the files, I had the issue with the function taking too long to run and freezing Rstudio. Looking at the instruction, the author mentioned that:
> Gsea takes a long time to run.  If you have already run GSEA manually or previously there is no need to re-run GSEA.  Make sure the gsea results are in the current directory and the notebook will be able to find them and use them.

So, eventually I've decided to use the installer version of GSEA and export the results to the directory. I initially set the max size to be 200, and min size to be 15, which are the parameters used in the GSEA homework entry. However, GSEA under these parameters only outputted 1 significantly up-regulated gene set at FDR < 0.25 (see screenshot below). I increased max size to 500 but it didn't yield any additional outputs. Eventually, on top of increasing the max, I decided to also loosen the significance threshold to be nominal p-value < 0.05, which gave me 327 upregulated and 345 downregulated gene sets.

![gsea_max_200](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/gsea_max200.png)

_Snapshot of GSEA output with max size = 200 and min size = 15._

## Cytoscape

First, I attempted to run Cytoscape in R using the `RCy3` package, following the tutorial. This quickly turned out to be failure as I was not able to connect to Cytoscape, either within the Docker environment or outside:

```R
> library(RCy3)
> cytoscapePing ()
Failed to execute: http://127.0.0.1:1234/v1/version
Error in fromJSON(content, handler, default.size, depth, allowComments,  : 
  Invalid JSON Node
```
Therefore, I've again decided to use the interactive installed version of Cytoscape to run the analysis.

![](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/GseaPreranked.png)

_Initial preview of the network before annotation and adjustment._

Initially, I was concerned that there is only one red dot (up-regulated) gene set in the network, and I tried to include more nodes by increasing the FDR q-value threshold. I tried FDR q-value threshold at 0.3, 0.35, and 0.4. At a threshold of 0.4, I was able to see more up-regulated gene sets being included, but also way more down-regulated gene sets being included as well. Below is an annotated enrichment map with FDR q-value threshold set to 0.4:

![](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/em_fdr04.png)

As you can see, the network contains a lot of clusters, but most of those are unrelated or only remotely related to the topic of this dataset. Thus, I decided to keep the threshold at 0.25 and only have 1 up-regulated pathway. Part of the reason for this is that it aligns with the findings from the thresholded ORA in assignment 2, where only 2 pathways were significantly enriched in the up-regulated genes, while many more pathways are enriched in the down-regulated genes.

![](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/gprofiler_up.png)
![](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/gprofiler_down.png)

_Manhattan plots of upregulated and downregulated ORA copied from Assignment 2_

After the above procedures, I ended up with the final annotated enrichment map:

![](https://github.com/bcb420-2023/JunNi_Du/blob/main/figures/A3/EM_grouped.png)

The rest of the report mostly consists of interpretation questions, thus I will not repeat myself here.

# Result

The .Rmd file of the A3 report can be found [here](https://github.com/bcb420-2023/JunNi_Du/blob/main/A3_JunNi_Du.Rmd).

The report can be compiled via the following code snippet using Docker:
```
docker run --rm -it -v ${PWD}:/home/rstudio/projects --user rstudio risserlin/bcb420-base-image /usr/local/bin/R -e "rmarkdown::render('/home/rstudio/projects/A3_JunNi_Du.Rmd',output_file='/home/rstudio/projects/A3_JunNi_Du.html')" > processing_output_filename
```

# Conclusion

Non-thresholded analysis serves a similar purpose as thresholded analysis in that they both aim to identify pathways related to a given set of differentially-expressed genes. Non-thresholded analysis has the advantage that it captures a broader picture of the molecular changes by including all genes, which can reveal novel pathways and functions but may also introduce noise and false positives. On top of that, non-thresholded analysis is generally more difficult to use and requires more knowledge in terms of statistics and bioinformatics. Ultimately, both are valid tools for gene enrichment analysis and the choice to use which depends on the research question, data quality, and biological context. 

# Reference
> [1] Isserlin, R. (2020, July 24). Enrichment Map Analysis Pipeline. Baderlab.github.io. https://baderlab.github.io/Cytoscape_workflows/EnrichmentMapPipeline/Protocol2_createEM.html  
> [2] Sawle, S. B. (2018, July 23). RNA-seq analysis in R. Bioinformatics-Core-Shared-Training.github.io. https://bioinformatics-core-shared-training.github.io/cruk-summer-school-2018/RNASeq2018/html/06_Gene_set_testing.nb.html#fgsea  
>  
> For a complete list of references used in the report, see the Reference section of the [html report](https://github.com/bcb420-2023/JunNi_Du/blob/main/A3_JunNi_Du.html) or the [BibTeX file](https://github.com/bcb420-2023/JunNi_Du/blob/main/misc/a3.bib).