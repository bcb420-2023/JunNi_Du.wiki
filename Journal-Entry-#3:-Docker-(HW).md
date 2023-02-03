This journal entry is for the submission of [Homework assignment - Docker](https://q.utoronto.ca/courses/294979/assignments/996631).

# Objective
**Objective:**  
- Create a Docker image based on the bcb420-base-image.
- Add the corresponding packages to the image.
- Create an R Notebook in the image that contains the matrix as outlined in the instructions.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-01-20  
**Data Completed:** &nbsp; 2023-01-20  
**Estimated Time:** &nbsp;&nbsp; 2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 hrs  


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
Note that this line needs to be run **in the directory that contains the dockerfile**.
1. Build docker image with
`docker build -t hw_journal_docker .`  
2. Run with `docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 hw_journal_docker`
3. Open up a browser and type `localhost:8787` into the URL bar.  
  Username: rstudio  
  Password: changeit

## R Notebook
Created the R Notebook and coded the matrix and fold change as outlined in the instruction.  
For each gene, the fold change is calculated as the log (base 2) ratio of the average of the 5 conditioned trials over the average of the 5 control trials.

# Result
- Completed the given tasks. The Dockerfile and R Notebook can be located [here](https://github.com/bcb420-2023/JunNi_Du/tree/main/journal_entry_Docker).

# Conclusion
- Gained a better understanding of Docker files, images, and containers, and how to work using a Docker image.

# Reference
> [1] Docker (2023). Containerize an application. [https://docs.docker.com/get-started/02_our_app/](https://docs.docker.com/get-started/02_our_app/)  
> [2] Steipe, B., & Isserlin, R. (2022). Docker. [https://bcb420-2023.github.io/R_basics/index.html#docker](https://bcb420-2023.github.io/R_basics/index.html#docker) 
 