# Objective
**Objective:**  
- Practice running a G:Profiler query given a list of genes and interpret its results.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-03-11  
**Data Completed:** &nbsp; 2023-03-11  
**Estimated Time:** &nbsp;&nbsp;  2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 hrs  

# Procedure
## Running the g:profiler Enrichment Analysis
Following the instruction, I downloaded [genelist.txt](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt) as input and ran a [g:profiler](https://biit.cs.ut.ee/gprofiler/gost) enrichment analysis [2] with the following parameters (other parameters remained default):
- Data sources: Reactome (REAC), GO biological process (GO:BP), and Wiki pathways (WP)
- Multiple hypothesis testing: Benjamini hochberg

# Result
The result of the query can be found [here](https://biit.cs.ut.ee/gplink/l/xSGAqklbT4).  
Note: More than one Ensembl ID was found for five of the genes in the list: _NCF1B, FOXP3, HLA-DQA1, ADAMS, SIGLEC5_. For these genes, the Ensembl ID with the most GO annotations is selected (if equal, the smaller Ensembl ID was selected).

## Answers to Questions in the Instruction
1. **What is the top term returned in each data source?**  

| Data Source  | Top Term Name | Top Term ID |
| --- | --- | --- |
| GO biological process (GO:BP) | immune system process  | GO:0002376 | 
| Reactome (REAC) | Immune System  | REAC:R-HSA-168256 |
| Wiki pathways (WP) | Allograft rejection | WP:WP2328 |

2. **How many genes are in each of the above genesets returned? (hint, in the Detailed results tab of g:profiler results if you click on the arrows next to the stats heading you will be able to see the number of genes in a term, number of genes in your query and number of genes in your query that are also in your term)**  

| Term Name | Term ID | # Genes in the Term (Geneset) |
| --- | --- | --- |
| immune system process | GO:0002376 | **2683** |
| Immune System  | REAC:R-HSA-168256 | **2041** |
| Allograft rejection | WP:WP2328 | **88** |

3. **How many genes from our query are found in the above genesets?**

| Term Name | Term ID | # Genes in the Term | # Genes in the Query | **# Genes in the Term (Geneset) AND in the Query** |
| --- | --- | --- | --- | --- |
| immune system process  | GO:0002376 | 2683 | 430 | **290** |
| Immune System  | REAC:R-HSA-168256 | 2041 | 334 | **220** |
| Allograft rejection | WP:WP2328 | 88 | 291 | **32**|

4. **Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?**   
The top terms after enforcing a size limit between 5 and 200 genes are shown below:

| Data Source  | Top Term Name | Top Term ID |
| --- | --- | --- |
| GO biological process (GO:BP) | antigen processing and presentation  | GO:0019882 | 
| Reactome (REAC) | Immunoregulatory interactions between a Lymphoid and a non-Lymphoid cell  | REAC:R-HSA-198933 |
| Wiki pathways (WP) | Allograft rejection | WP:WP2328 |

The top term for Reactome and GO biological process did change after limiting the size of the returned genesets to 5 to 200, while the top term for Wiki pathways remained the same. This is expected since the term size for the original top terms for Reactome (Immune System: 220) and GO biological process (immune system process: 290) are both larger than 200, which would have been filtered after the size restriction. The top term for the original WikiPathways has a size of 88, which is still within the constraint after filtering.

5. **Which of the 4 ovarian cancer expression subtypes do you think this list represents?**  
The Cancer Genome Atlas (TCGA) classified high-grade serous ovarian carcinoma (HGSOC) into four molecular subtypes [1]:
    - **Mesenchymal**:  characterized by high expression of HOX genes and markers for myofibroblasts (FAP) and microvascular pericytes (ANGPTL2, ANGPTL1), which are suggestive of increased stromal components.
    - **Immunoreactive**: characterized by high expression of T-cell chemokine ligands (CXCL11, CXCL10) and the receptor (CXCR3), indicating an immune cell infiltration.
    - **Differentiated**: characterized by high expression of ovarian tumor markers (MUC16, MUC1) and with expression of the secretory fallopian tube maker (SLPI).
    - **Proliferative**: characterized by high expression of transcription factors such as (HMGA2, SOX11), low expression of ovarian tumor markers (MUC1, MUC16) and high expression of proliferation markers (MCM2, PCNA).  

The provided list of genes most likely represents the **immunoreactive** subtype of ovarian cancer expression. For all three data sources, the most significant terms (with the smallest p-values) associated with this gene set are related to immune system process and response, leukocyte activation, cytokine signalling, T cell activation, etc., which all fall under the ontology of the immune system. 


6. **Bonus: The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?**  
TFEC is found in the following pathways from the GO:BP source:

| Term Name | Term ID |
|---|---|
| response to stimulus | GO:0050896 |
| response to stress | GO:0006950 |
| cellular response to stimulus | GO:0051716 |
| positive regulation of biological process | GO:0048518 |
| regulation of cellular process | GO:0050794 |
| biological regulation | GO:0065007 |
| regulation of biological process | GO:0050789 |
| positive regulation of cellular process | GO:0048522 |
| positive regulation of macromolecule metabolic process | GO:0010604 |
| positive regulation of metabolic process | GO:0009893 |
| negative regulation of cellular process | GO:0048523 |
| negative regulation of biological process | GO:0048519 |
| regulation of gene expression | GO:0010468 |
| regulation of metabolic process | GO:0019222 |
| regulation of macromolecule metabolic process | GO:0060255 |
| cellular process | GO:0009987 |
| positive regulation of nitrogen compound metabolic process | GO:0051173 |
| negative regulation of metabolic process | GO:0009892 |
| positive regulation of cellular metabolic process | GO:0031325 |
| response to abiotic stimulus | GO:0009628 |
| positive regulation of cellular biosynthetic process | GO:0031328 |

Based on the above, TFEC is associated with multiple cellular, metabolic, and biological processes. It is difficult to identify a more specific sub-area that TFEC is involved in. Based on TFEC's profile on GeneCards, it encodes a transcriptional activator that belongs to the micropthalmia family, which is involved in the regulation of multiple cellular processes.[3] Then, it makes sense that TFEC showed up in many loosely-related pathways.

# Conclusion
G:profiler is a convenient tool for identifying pathways and performing enrichment analyses for a group of genes. Similar to the identification of ovarian subtype in this exercise, I can think of its applications to the identification and subtyping of other diseases based on a patient's gene expression composition.

# Reference
> [1] Chen, G. M., Kannan, L., Geistlinger, L., Kofia, V., Safikhani, Z., Gendoo, D. M. A., Parmigiani, G., Birrer, M., Haibe-Kains, B., & Waldron, L. (2018). Consensus on Molecular Subtypes of High-Grade Serous Ovarian Carcinoma. Clinical Cancer Research, 24(20), 5037–5047. https://doi.org/10.1158/1078-0432.ccr-18-0784  
> [2] Raudvere, U., Kolberg, L., Kuzmin, I., Arak, T., Adler, P., Peterson, H., & Vilo, J. (2019). g:Profiler: a web server for functional enrichment analysis and conversions of gene lists (2019 update). Nucleic Acids Research, 47(W1), W191–W198. https://doi.org/10.1093/nar/gkz369  
> [3] TFEC transcription factor EC [Homo sapiens (human)] - Gene - NCBI. (n.d.). Www.ncbi.nlm.nih.gov. Retrieved March 12, 2023, from https://www.ncbi.nlm.nih.gov/gene?Db=gene&Cmd=DetailsSearch&Term=22797