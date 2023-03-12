This journal entry is for the submission of [Assignment #1 - Data set selection and initial Processing](https://q.utoronto.ca/courses/294979/assignments/990544?module_item_id=4287822).

# Objective
**Objective:**  
- Select a dataset of interest and perform pre-processing, visualization, and normalization.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2023-02-02  
**Data Completed:** &nbsp;2023-02-14   
**Estimated Time:** &nbsp;&nbsp;5 hrs   
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10 hrs  


# Procedure
## Select an Expression Data Set
- I had an issue using the GEOmetadb package in R to search for datasets, so I had to use the web version of GEO [https://www.ncbi.nlm.nih.gov/geo/](https://www.ncbi.nlm.nih.gov/geo/). I encounter the following issue when using the GEOmetadb package: `Error in download.file(url_geo, destfile = localfile, mode = "wb") : cannot open URL 'http://starbuck1.s3.amazonaws.com/sradb/GEOmetadb.sqlite.gz'` which a few other students has also encountered.

> **Dataset of Interest** (Feb.03: approved by the professor)  
> **[GSE186950](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE186950)**: Glucocorticoids inhibit human hematopoietic stem cell differentiation toward a common ILC precursor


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