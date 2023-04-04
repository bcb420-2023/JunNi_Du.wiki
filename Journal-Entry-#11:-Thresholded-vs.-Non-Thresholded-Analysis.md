# Objective
**Incentive:**  
- In class, we were introduced to both the thresholded and non-thresholded methods for gene enrichment analysis. This entry summarizes and further explores their differences and when to use which one.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-04-03  
**Data Completed:** &nbsp; 2023-04-03  
**Estimated Time:** &nbsp;&nbsp; 1 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 hrs  

--- 

One of the main challenges in genomics and system biology is to interpret the vast amount of biologic and genomic data, and extract meaningful biological insights. Gene enrichment analysis is a widely used method to identify enriched biological pathways and gene sets from large genomic datasets.

There are two main approaches to gene enrichment analysis: thresholded and non-thresholded analysis. 

* Thresholded analysis involves setting a threshold value to define significant genes based on their statistical significance, expression level, or fold change and then performing the enrichment analysis on this subset of genes. This approach reduces the complexity of the data and can increase the power to detect relevant pathways, but it may also result in a loss of information and miss important biological signals.

* Non-thresholded analysis includes all genes in the enrichment analysis regardless of their statistical significance or expression level. This approach captures a broader picture of the molecular changes and can reveal novel pathways and functions, but it may also introduce noise and false positives.

The choice between thresholded and non-thresholded analysis depends on several factors, including the research question, data quality, and biological context. Thresholded analyses is often preferred when the goal is simply to identify the most significantly affected pathways or functions. For example, in cancer research, researchers may want to focus on highly dysregulated genes that are likely to drive tumour progression. In this case, thresholding the data can help to prioritize the most relevant genes and pathways. It is easy to perform and requires little statistic or bioinformatics knowledge. Non-thresholded analysis, on the other hand, maybe more appropriate when the goal is to explore the full range of molecular changes and uncover novel biological insights. For example, in a study of developmental biology, researchers may want to examine all genes that are expressed during a specific stage of development, regardless of their level of significance. In this case, non-thresholded analysis can provide a more comprehensive view of the biological processes involved in the developmental program. The process is more complicated, and you will need some prior knowledge to understand the outputs.

It is worth noting that both thresholded and non-thresholded analysis have their advantages and limitations. Thresholding the data can reduce noise and increase the power to detect relevant pathways, but it may also result in a loss of information and miss important biological signals. Non-thresholded analysis can capture a broader picture of the molecular changes and reveal novel pathways and functions, but it may also introduce noise and false positives.

# Tool Options

There are several software and tools available to perform thresholded and non-thresholded gene enrichment analyses. Here are some examples:

* Thresholded Analysis: [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) is a web-based tool for functional enrichment analysis and clustering of gene lists. It can be used to analyze high-throughput genomics data such as microarray and RNA-seq data in an interactive and user-friendly manner. The tool integrates data from various databases such as GO, KEGG, Reactome, and TRANSFAC to identify enriched biological pathways, Gene Ontology terms, transcription factor binding sites, and protein domains within a given gene set. 

* Non-Thresholded Analysis: [Gene Set Enrichment Analysis (GSEA)](http://www.gsea-msigdb.org/gsea/index.jsp) is a popular software for thresholded analysis that identifies enriched pathways or gene sets based on predefined gene sets. GSEA calculates an enrichment score for each pathway or gene set by assessing the distribution of genes within the set relative to the rest of the genome. 

* Both Thresholded and Non-Thresholded Analysis: [clusterProfiler](https://guangchuangyu.github.io/software/clusterProfiler/) is an R package that supports both thresholded and non-thresholded analysis. It provides functions for gene set enrichment analysis, pathway analysis, and gene ontology analysis, among others. The package also supports several annotation databases and allows users to customize their analysis by specifying their own gene sets or pathways. (that being said, it does have some learning curve. I attempted to use this package to automate enrichment analysis for Assignment 3, but encountered some challenges and eventually wasn't able to do it.)

* Combination of Thresholded and Non-Thresholded Analysis: [iDEP](http://bioinformatics.sdstate.edu/idep96/) is a web-based tool that integrates both thresholded and non-thresholded analysis. It provides a user-friendly interface for performing several types of gene enrichment analysis, including pathway analysis, GO analysis, and transcription factor analysis. iDEP also offers several visualization options, such as heatmaps and volcano plots, to aid in data interpretation. I stumbled upon this tool while looking for additional methods to perform thresholded/non-thresholded analysis, and although I was not able to play with it in this course, iDEP does seem to be a solid option for gene enrichment analysis.

In summary, gene enrichment analysis is a powerful tool for interpreting high-throughput genomic data and identifying enriched biological pathways and gene sets. The choice between thresholded and non-thresholded analysis depends on the research question, data quality, and biological context. Researchers should carefully consider the advantages and limitations of each method and select the most appropriate approach to ensure the robustness and reproducibility of their findings.

# Reference
> [1] Reimand, J., Isserlin, R., Voisin, V., Kucera, M., Tannus-Lopes, C., Rostamianfar, A., Wadi, L., Meyer, M., Wong, J., Xu, C., Merico, D., & Bader, G. D. (2019). Pathway enrichment analysis and visualization of omics data using g:Profiler, GSEA, Cytoscape and EnrichmentMap. Nature Protocols, 14(2), 482–517. https://doi.org/10.1038/s41596-018-0103-9