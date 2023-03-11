# Objective
**Objective:**  
- Explore an annotation source of choice (in this case, gnomAD) and answer questions as outlined in the instruction.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-03-10  
**Data Completed:** &nbsp; 2023-03-11  
**Estimated Time:** &nbsp;&nbsp; 2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 hrs  

# Procedure
## Finding an Annotation Data Set ## 
Based on Lecture 7, I selected [gnomeAD (Genome Aggregation Database)](https://gnomad.broadinstitute.org/) as the annotation source to explore for this journal entry. I am currently working with some data from this dataset for my BCB430Y project so I am interested in formally exploring this dataset.

# Result
1. **What sort of data is it? What sort of information does it offer us?**  
The gnomAD database is composed of human exome and genome sequences from studies around the world (a complete list of contributing projects and contributors can be found [here](https://gnomad.broadinstitute.org/about)). All raw data collected from the projects were re-processed through equivalent pipelines and jointly variant-called so that they can serve as references for allele frequencies and genetic variants for many disease studies.  
On top of the core gnomAD releases, gnomAD also contains datasets from secondary analyses that were created using the core gnomAD releases, such as:
    * loss-of-function curation results: the predicted value of a gene's intolerance to mutations based on their loss-of-function variants.
    * linkage disequilibrium location (grouped by race): regions where an allele of one genetic variant is inherited or correlated with an allele of a nearby genetic variant within a given population.
    * genomic constraint: reduction in a gene's variation or shift in the allele frequency distribution compared to an expectation.

2. **When and where was it published? Was it published?**  
gnomAD was originally launched in 2014 as the Exome Aggregation Consortium (ExAC), which was published by Lek et al. (2016) in Nature on August 17, 2016 (https://doi.org/10.1038/nature19057). There are several publications regarding this dataset as updates were released throughout the years, and the current flagship paper, as defined in its [terms of use](https://gnomad.broadinstitute.org/policies), is **The mutational constraint spectrum quantified from variation in 141,456 humans** by Karczewski et al., published in Nature on May 27, 2020 (https://doi.org/10.1038/s41586-020-2308-7).  
There are also many publications on the release of datasets derived from the core gnomAD dataset, a full list can be found [here](https://gnomad.broadinstitute.org/publications).

3. **Is this annotation set updated regularly or is it a static source?**  
This annotation set is updated regularly. The latest major release, [v3.1](https://gnomad.broadinstitute.org/news/2020-10-gnomad-v3-1/), took place on October 29, 2020. Since then, there have been multiple minor releases, with the latest one being the [incorporation of short tandem repeat calls to gnomAD v3.1](https://gnomad.broadinstitute.org/news/2022-01-the-addition-of-short-tandem-repeat-calls-to-gnomad/), which took place on January 21, 2022.

4. **Where can I find this data? (link to the download web address or ftp site or publication where it can be found)**  
The full gnomAD dataset, including the core release and datasets from secondary analyses, are released publicly via https://gnomad.broadinstitute.org/downloads.  
A web version of the database is also available at https://gnomad.broadinstitute.org/ for quick lookups for single genes.

5. **How is the data formatted and released? Does it exist in some sort of standard file format?**  
The core dataset is released in Variant Call Format (VCF), with one file for each chromosome. The core dataset is also available as a [BigQuery dataset](https://console.cloud.google.com/marketplace/product/broad-institute/gnomad), available on Google Cloud, and as a [Hail Table](https://hail.is/docs/0.2/hail.Table.html).  
Datasets from secondary analyses are released in a few different formats, depending on the nature of the dataset. For example, the structural variants dataset is released in VCF and Browser Extensible Data (BED) format, while the loss-of-function curation results are released in a Tab-Separated Values (TSV) format.

6. **What identifiers are associated with these annotations?**  
Gene annotations, such as location and loss-of-function score, are primarily identified based on the gene HUGO symbol (e.g. _EP300_). Additional identifiers like Ensembl gene ID and Ensembl canonical transcript are also available for certain genes. For structural variant annotations, each structural variant is assigned a unique ID. For example, _1-55051215-G-GA_ represents an insertion of A after G on position 55051215 in chromosome 1.

# Conclusion
Despite having prior experience working with gnomAD, specifically the loss-of-function results, it's still informational to have a systematic overview of the database. Overall, gnomAD is a comprehensive database for the human genome and it is especially useful in genome-wide association studies.

# Reference
> [1] Karczewski, K. J., Francioli, L. C., Tiao, G., Cummings, B. B., Alföldi, J., Wang, Q., Collins, R. L., Laricchia, K. M., Ganna, A., Birnbaum, D. P., Gauthier, L. D., Brand, H., Solomonson, M., Watts, N. A., Rhodes, D., Singer-Berk, M., England, E. M., Seaby, E. G., Kosmicki, J. A., & Walters, R. K. (2020). The mutational constraint spectrum quantified from variation in 141,456 humans. Nature, 581(7809), 434–443. https://doi.org/10.1038/s41586-020-2308-7  
> [2] Lek, M., Karczewski, K. J., Minikel, E. V., Samocha, K. E., Banks, E., Fennell, T., O’Donnell-Luria, A. H., Ware, J. S., Hill, A. J., Cummings, B. B., Tukiainen, T., Birnbaum, D. P., Kosmicki, J. A., Duncan, L. E., Estrada, K., Zhao, F., Zou, J., Pierce-Hoffman, E., Berghout, J., … MacArthur, D. G. (2016, August 17). Analysis of protein-coding genetic variation in 60,706 humans. Nature News. Retrieved March 11, 2023, from https://www.nature.com/articles/nature19057 

