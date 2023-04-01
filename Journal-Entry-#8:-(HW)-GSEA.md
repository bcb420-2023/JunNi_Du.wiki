This journal entry is for the submission of [Homework assignment (Journal entry) - GSEA](https://q.utoronto.ca/courses/294979/assignments/990549?module_item_id=4287880).

# Objective
**Objective:**  
- objective 1

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-03-27  
**Data Completed:** &nbsp; 2023-03-  
**Estimated Time:** &nbsp;&nbsp; 2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  hrs  


# Procedure
## Running GSEA
A query of GSEA preranked analysis was run using the following inputs, on [GSEA 4.3.2 for Windows](http://www.gsea-msigdb.org/gsea/index.jsp):
- [mesenchymal vs immuno rank file (.rnk)](https://github.com/bcb420-2020/Student_Wiki/blob/master/MesenvsImmuno_RNASeq_ranks.rnk)
- genesets from the [baderlab geneset](http://download.baderlab.org/EM_Genesets/) collection from March 1, 2021.
    - the file was downloaded via R using the code snippet provided in lecture 10:
> ```R
> gmt_url = "http://download.baderlab.org/EM_Genesets/current_release/Human/symbol/"
> # list all the files on the server
> filenames = getURL(gmt_url)
> tc = textConnection(filenames)
> contents = readLines(tc)
> close(tc)
> # get the gmt that has all the pathways and does not include terms inferred
> # from electronic annotations(IEA) start with gmt file that has pathways only
> rx = gregexpr("(?<=<a href=\")(.*.GOBP_AllPathways_no_GO_iea.*.)(.gmt)(?=\">)", contents,
>               perl = TRUE)
> gmt_file = unlist(regmatches(contents, rx))
> data_dir  = '~/BCB420_git'
> dest_gmt_file <- file.path(data_dir, gmt_file)
> download.file(paste(gmt_url, gmt_file, sep = ""), destfile = dest_gmt_file)
> ```
- maximum geneset size: 200
- minimum geneset size: 15
- collapse/remap to gene symbols: No_Collapse
- gene set permutation: 1000 (default)
- all other settings were left as default

# Result
The query was successful but with 1 warning:
> There were duplicate row identifiers in the specified ranked list. One id was arbitarilly choosen. Details are below.  
> Generally this is OK but if you want to avoid this, edit your ranked list so that all row ids are unique  
> \# of row ids in original dataset: 15195  
> \# of row UNIQUE ids in original dataset: 15194  
> The duplicates were  
> SLC35E2	  

Since this warning only occured for 1 gene out of the 15195 genes and is resolved by GSEA, I chose to ignore the warning.

## Answers to Instruction Questions
1. **Explain the reasons for using each of the above parameters.**  
Of the two input files, the mesenchymal vs immuno rank file (.rnk) contains the ranked list of gene expressions that we want to analyze with GSEA. The genesets (.gmt) file from the Baderlab geneset contains gene set data, such as pathways (e.g. GO biological process) and the genes in each pathway. This is the reference that we base our analyses on. The gene set permutations are the number of randomizations we want our GSEA query to perform. The maximum and minimum geneset size controls the size of genesets we get back in our results, similar to what was done in the [G:Profiler assignment](https://github.com/bcb420-2023/JunNi_Du/wiki/Journal-Entry-%236:-(HW)-G:Profiler). Controlling and adjusting for the maximum and minimum geneset size allows us to extract out the genesets that are truly significant to our input.

2. **What is the top gene set returned for the Mesenchymal sub type? What is the top gene set returned for the Immunoreactive subtype? For each of the genesets answer the below questions:**
    1. **What is its pvalue, ES, NES and FDR associated with it.**
    2. **How many genes in its leading edge?**
    3. **What is the top gene associated with this geneset.**

|  | **p-value** | **ES** | **NES** |**FDR** | **How many genes in its leading edge?** | **What is the top gene associated with this geneset.**|
| --- | --- | --- | --- |--- | --- |--- |
| Mesenchymal subtype |   |  | ||  | |
| Immunoreactive subtype  |  |  | ||  | |

# Conclusion


# Reference
> [1]