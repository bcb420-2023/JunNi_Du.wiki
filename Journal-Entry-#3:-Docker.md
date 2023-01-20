This journal entry is for the submission of [Homework assignment - Docker](https://q.utoronto.ca/courses/294979/assignments/996631).

# Objective
**Objective:**  
- Create a Docker image based on the bcb420-base-image.
- Add the corresponding packages to the image.
- Create a RNotebook in the image that contains the matrix as outlined in the instructions.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2022-01-20  
**Data Completed:** &nbsp; 2022-01-20  
**Estimated Time:** &nbsp;&nbsp; 2 hr  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 hr  


# Procedure
## Create Docker Image
1. Create a docker file in the desired directory via `type nul > Dockerfile`.
2. Build the docker file:
```
# inherits from the base image
FROM risserlin/bcb420-base-image

# install additional packages
RUN R -e "BiocManager::install('DESeq2')"
RUN R -e "install.packages('pheatmap', dependencies=TRUE, repos='http://cran.rstudio.com/')"
```
- note: packages on CRAN needs attribute `repos='http://cran.rstudio.com/'`; packages from Bioconductor needs `BiocManager::` prefix.


## Build and Run the Image

## R Notebook


# Result



# Conclusion

**Next Step:**


# Reference

 