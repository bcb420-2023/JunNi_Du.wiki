# Objective
**Objective:**  
- Set up my repository in the bcb420-2023 organization.
- Set up Student Wiki, with a home page and the first journal entry.
- Install & set up Docker.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-01-09  
**Data Completed:** &nbsp; 2023-01-09  
**Estimated Time:** &nbsp;&nbsp; 2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2 hrs  


# Procedure
## Repository Set up
1. Submitted issue in the Student Wiki repo, and received an invitation to individual repository & student team.  
2. Edited Home page to include personal information and copyright.  
   - Additional helpful Markdown syntax can be found [here](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax). 
3. Created my first journal entry (this one).


## Docker Installation & Set up
1. Installed [Docker Desktop](https://www.docker.com/products/docker-desktop/).  
2. Created container from `risserlin/bcb420-base-image`.  
   - In Windows Power Shell, navigate to the target directory, then run:  
`docker run -e PASSWORD=changeit --rm -v ${PWD}:/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2023`
   - After the download finishes, the bcb420 image should show up in Docker Desktop.  
   - To access RStudio using Docker, open up a browser and type `localhost:8787` into the URL bar.  
      - Username: rstudio  
      - Password: changeit
3. Explored around RStudio and confirmed that files are correctly saved on the local machine after exiting Docker.  

### Issue (Resolved)  
I initially installed the latest version of Docker (4.15.0) onto my Windows 10 Home machine. After downloading the image, Docker froze with 100% memory usage. The issue was resolved after downgrading Docker to version 4.4.2.  


# Result
- Set up course repo and student wiki. 
- Set up Docker with functioning bcb420 image.  


# Conclusion
**Next Step:** Work through the preparatory material & R basics in preparation for the quiz.  


# Reference
> [1] Github (2023). Basic writing and formatting syntax. [https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)  
> [2] Steipe, B., & Isserlin, R. (2022). Docker. [https://bcb420-2023.github.io/R_basics/index.html#docker](https://bcb420-2023.github.io/R_basics/index.html#docker)  
> [3] Steipe, B., & Isserlin, R. (2019). Your Course Journal. [https://bcb420-2023.github.io/General_course_prep/journal.html](https://bcb420-2023.github.io/General_course_prep/journal.html) 
 