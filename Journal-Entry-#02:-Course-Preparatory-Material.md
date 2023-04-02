# Objective
**Objective:**  
- Work through the general course prep, R basics, and Bioinformatics basics material in preparation for the quiz.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-01-09  
**Data Completed:** &nbsp; 2023-01-14  
**Estimated Time:** &nbsp;&nbsp; 2 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3 hrs  


# Procedure
Note: not all topics are recorded in this journal since there is an overlap with what was taught in MGY441.

## General Course Prep
- worked through the materials on setting up a course journal and how to record a journal entry.


### Plagiarism
- Full Disclosure Policy: any material that is not your own (e.g. reused, quoted, paraphrased, summarized, etc.) needs to be referenced.  
- put references into commons for R codes; code copied from online sources (e.g. Stack Overflow) needs to include a link to the post and the author's name.    
- use APA citation format.  


### Data Backup
- all course materials are backed-up in this repo.


## R Basics
- R and RStudio are already installed.
- Docker was installed & configured in [Account Set up](https://github.com/bcb420-2023/JunNi_Du/wiki/Journal-Entry-%231:-Account-Set-up).


### R Packages
- explored functions such as `library()`, `search()`, `ls("package:[package name]")` that helps in exploring an R package.
#### Task 5
```
> seqinr::words(3, c("A", "G", "C", "U"))
 [1] "AAA" "AAG" "AAC" "AAU" "AGA" "AGG" "AGC" "AGU" "ACA" "ACG" "ACC"
[12] "ACU" "AUA" "AUG" "AUC" "AUU" "GAA" "GAG" "GAC" "GAU" "GGA" "GGG"
[23] "GGC" "GGU" "GCA" "GCG" "GCC" "GCU" "GUA" "GUG" "GUC" "GUU" "CAA"
[34] "CAG" "CAC" "CAU" "CGA" "CGG" "CGC" "CGU" "CCA" "CCG" "CCC" "CCU"
[45] "CUA" "CUG" "CUC" "CUU" "UAA" "UAG" "UAC" "UAU" "UGA" "UGG" "UGC"
[56] "UGU" "UCA" "UCG" "UCC" "UCU" "UUA" "UUG" "UUC" "UUU"
```
- more packages can be found on CRAN and Bioconductor. Alternatively, the `sos` package has the `findFn` function to find function based on description.
  - e.g. `sos::findFn("moving average")`


### R Syntax
- don't name variables with names that are reserved for function parameters (e.g. `col`) or commands for the debugger (e.g. `c`, `f`).  


### R Scalars and Vectors  
**Scalars**
- vectors of length 1
- use L (e.g. `c <- 7L`) to initialize an integer
- floating point error: due to how numbers are stored in binary on the computer, decimal numbers may not be stored exactly.
```
> objectInfo( as.numeric("3.141592653") ) 
object contents:[1] 3.141592653000000012753
```

**Vectors**
- an ordered list of items of the same type.
- `c()`: concatenates items into a vector.
  - hierarchy for coercion is: raw < logical < integer < double < complex < character < list.
- use negative indices to exclude elements/rows. e.g. `a <- -(1:4)` excludes the first four elements.
- `summary(myVec)` returns min, 1st quadrant, median, mean, 3rd quadrant, max.
- in 3D, the order of the indices is `[<rows>, <columns>, <slices>]`.

**Data Frames**
- read .tsv files or .csv files into a data frame using `read.table()`.
- `objectInfo(df)` returns the structure of the data frame.

**Lists**
- can contain elements of different types.
- create a list using `list()` function.
- elements can be accessed by their index using `[[]]`, or by their name using the `$` operator.

**Subsetting and Filtering**

`grep()`
- matches substrings in strings, `grep(<substring>, <strings>)`
- use `^` to look for strings that start with the substring.
- `grepl()` returns a logical vector of the same length as the input, which is `TRUE` if the string contains the substring, and `FALSE` otherwise.

**Control Structures**
- in for loops, use `seq_along(n)` instead of `range(n)` since `range` would output an error if the vector has length 0, but `seq_along` will simply not run the loop.  

**Plots**
- went through many types and customization options for plots in R. 
- for future references: [R Plots](https://bcb420-2023.github.io/R_basics/r-plots.html#task-27)

**Coding Style**
- define global constants at the beginning of the code and use all caps
- don’t import entire package via `library()`, instead use the `::()` syntax to specify the functions (e.g. `package::function(argument)`)

Global State
- don’t use global assignment `<<-` in functions.
- use `set.seed()` outside of the function to reproduce the same output. Make sure to reset the Random Number Generator with `set.seed(NULL)` after.
- use `writeRDS()` / `readRDS()` instead of `save()` / `load()` to avoid accidentally overwriting objects with the same name. 

Functions and Conditionals
- write out function arguments even if they're the default. e.g. `sort(x, decreasing = FALSE)`
- use `return(invisible(NULL))` if the function doesn’t return anything

- end code with an `# [END]` comment

## Bioinformatics Basics
### Abstractions for Bioinformatics
Abstractions: concepts that map to biological entities and can be represented in a computer.
- the abstraction is not the biology but it must be able to be mapped back to biological entities.
- to structure an abstraction:
  1. define labels
      - numerically controlled vocabulary: e.g. atomic number is the number of protons.
      - synonym-constrained vocabulary: if there’re too many synonyms, we need to map them to the canonical label.
  2. structure relationships
- ontology: a set of terms + a set of relationships between them

### Storing Data
- complex data can be stored in data frames and lists in R, or in a database using MySQL.
- reasons for using MySQL (or other database systems):
  1. Scalability: optimized to work with large datasets.
  2. Concurrency: when several users need to access the data at the same time.
  3. ACID compliance. [ACID](https://en.wikipedia.org/wiki/ACID) 
      - Atomicity: Each transaction is handled "indivisibly": it either succeeds fully, with all requested elements or not at all. 
      - Consistency: Database will always be in a valid state (data validation).
      - Isolation: Concurrent transactions should behave the same as if executed serially.
      - Durability: A committed transaction remains permanently committed, even in the event that the database crashes or later errors occur.
- most concepts regarding data models are similar to what was taught in CSC343.

### Bioinformatics Databases
- Primary databases are archives of experimental results (e.g. GenBank, dbEST, PDB, PubMed).
- Secondary databases curate compilations and interpretations (e.g. RefSeq, SwissProt, UniGene).

- Browsed through the current Database Issue fo NAR, and visited the current Web Service Issue of NAR.

### NCBI Database and Services
- explored the NCBI database and searched for protein "mbp1".
- explored advanced search options using the [Entrez](https://www.ncbi.nlm.nih.gov/books/NBK3837/) system.

#### A Shortcut to Access Literature via UofT Library Access
```
javascript:(function(){var url=window.location.href;var re=/\/([\w.]+)\/(.*$)/;var match=url.match(re);var newURL="http://"+match[1]+".myaccess.library.utoronto.ca/"+match[2];window.location.href=newURL;})();void 0
```
Save the above code as a bookmark, and when you encounter a journal that requires subscriptions, click on the bookmark and it will take you to the UofT login page.

# Result
- worked through the general course prep, R basics, and Bioinformatics basics material.

# Conclusion
- most content overlaps with MGY441, but some areas needed to be refreshed.  

**Next Step:** Do the mock quiz next Tuesday.


# Reference
> [1] Steipe, B. (2017). Bioinfo Prep. [https://bcb420-2023.github.io/Bioinfo_Basics/](https://bcb420-2023.github.io/Bioinfo_Basics/)  
> [2] Steipe, B., & Isserlin, R. (2019). General Course Prep. [https://bcb420-2023.github.io/General_course_prep/](https://bcb420-2023.github.io/General_course_prep/)  
> [3] Steipe, B., & Isserlin, R. (2019). R Basics. [https://bcb420-2023.github.io/R_basics/](https://bcb420-2023.github.io/R_basics/)






















