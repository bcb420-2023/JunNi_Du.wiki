This journal entry is for the submission of [Assignment #2 - Differential Gene expression and Preliminary ORA](https://q.utoronto.ca/courses/294979/assignments/990545?module_item_id=4287866).

# Objective
**Objective:**  
- using the normalized expression data from Assignment 1, rank your genes according to differential expression.
- Perform thresholded over-representation analysis to highlight dominant themes of the top set of genes in the dataset

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2023-03-1  
**Data Completed:** &nbsp;2023-03-   
**Estimated Time:** &nbsp;&nbsp;5 hrs   
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; hrs  

# Introduction
## Information Regarding the Dataset
The dataset that I have selected from Assignment 1 is: 
> **[GSE186950](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE186950)**: Glucocorticoids inhibit human hematopoietic stem cell differentiation toward a common ILC precursor

# Procedure


## Clean the data and map to HUGO symbols
* There aren't any duplicate genes in the dataset, but some genes have their antisense (non-coding RNA) treated as separate entities.
* Most of the genes are already in their HUGO gene symbol form, but a few of them are in Genbank Accession ID form or other unknown formats. There isn't a specific attribute in `getBM` for accession IDs, and so I attempted to map the Accession IDs using instructions in this post on BioStar: https://www.biostars.org/p/213008/ using attribute `protein_id` and `embl`, but it didn't yield any matches. The total number of unmapped genes only comprise of 6.8% of the total number of genes, so removing them does not reduce the size of the data set too much.

## Apply Normalization
* Used TMM normalization since the data is near-normally distributed.
* Plots before and after normalization looks the same. This could possible due to the data being close to normally distributed already.

# Result
* All of the plots and data can be found in the report: [Rmd](https://github.com/bcb420-2023/JunNi_Du/blob/main/a1.Rmd) [HTML](https://github.com/bcb420-2023/JunNi_Du/blob/main/a1.html)
* Ran the Docker code snippet posted on the Quercus assignment page and I was able to compile my report.

# Conclusion
* It was challenging to find a suitable data set. Some were to complicated or poorly presented, or un-suitable for this assignment (e.g. mouse).
* I expected my data set to be easy to work with since most are already in HUGO gene symbol format, but it turns out to be more complicated as the ones missing the gene symbol are annotated with several different formats.

# Reference
See the Reference section of the [html report](https://github.com/bcb420-2023/JunNi_Du/blob/main/a1.html) or the [BibTeX file](https://github.com/bcb420-2023/JunNi_Du/blob/main/misc/a1.bib).