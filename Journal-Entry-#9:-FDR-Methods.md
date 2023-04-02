# Objective
**Objective:**  
- To explore the types of false discovery rate (FDR) methods introduced in lecture 6, and when to use each one.

**Date Started:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2023-04-01  
**Data Completed:** &nbsp; 2023-04-01  
**Estimated Time:** &nbsp;&nbsp; 1.5 hrs  
**Actual Time:** &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1 hrs  

# Incentive
I was first introduced to the topic of FDR during my BCB430 project, where I analyzed the associations between multiple phenotypes and genetic factors. I was excited when I found several significant associations (yay!), but almost all of them failed the FDR correction (noo!). So, why do we care about FDR at all?

# What is FDR, and why do we use it?

As bioinformaticians, we often conduct statistical tests to determine whether a hypothesis is true or false. However, we also work with tons of data at a time, and the more tests we perform, the higher the likelihood of making a false discovery just due to random chance. To counter this issue, the concept of the false discovery rate (FDR) was created.

The FDR is the proportion of false positive results among all positive results. In other words, it is the probability that a significant result is actually a false positive. We use FDR to adjust the p-values of multiple comparisons, such as in genome-wide association studies or microarray analyses.

# Types of FDR

## Bonferroni FDR 
The Bonferroni FDR is the most simple and conservative FDR method, as it simply multiplies the p-value by the number of comparisons made. For example, if we conduct 10 statistical tests, and have one association with p-value = 0.05, the Bonferroni FDR multiplies the p-value by 10, resulting in 0.5 which is no longer significant if we set the p-value threshold to be 0.05. It is often considered too conservative, making it very difficult to detect true positives.

## Benjamini-Hochberg FDR 
The Benjamini-Hochberg FDR is one of the most commonly used FDR methods. It is less conservative than the Bonferroni FDR, making it more powerful in detecting true positives. For example, if we conduct 10 statistical tests, the Benjamini-Hochberg FDR ranks the p-values from smallest to largest and if we set 0.05 as the threshold, the FDR corrected p-value is calculated as (i/10)*0.05 where i = rank of the p-value. The BH-FDR provides more flexibility to our calculations, but it may be too liberal in some cases, leading to an increased number of false positives.

## Benjamin-Yekutieli FDR
The Benjamin-Yekutieli FDR is a modification of the Benjamini-Hochberg FDR that accounts for the correlation between the tests. It is more accurate than the Benjamini-Hochberg FDR in controlling the FDR in large-scale multiple testing problems. For example, if we conduct 10 statistical tests that are highly correlated, the Benjamin-Yekutieli FDR adjusts the significance level based on the number of independent tests rather than the total number of tests. However, it may be more computationally intensive than the other FDR methods.

# FDR Calculation in R
The most common way to perform FDR corrections in R is via the [`p.adjust()`](https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/p.adjust) function available in the `stats` R package. You can feed in one or more p-values (as a vector) to the function and specify the FDR method, e.g. `p.adjust(pvalues, method = "BH")`. It supports several methods, such as:
- Bonferroni correction (`"bonferroni"`)
- Benjamini & Hochberg (`"BH"` or its alias `"fdr"`)
- Benjamini & Yekutieli (`"BY"`)
- Holm (`"holm"`)
- Hochberg (`"hochberg"`)
- Hommel (`"hommel"`) 

(as I'm typing this out, I can't help but realize that all these mathematicians/statisticians have really similar-sounding names!)

# Conclusion
In summary, the FDR is an important statistical concept that helps researchers control the risk of making false discoveries. Different FDR methods have their own advantages and disadvantages, and the choice of method should depend on the nature of the data and the research question. Ultimately, the appropriate use of FDR can enhance the validity and reproducibility of scientific findings. Still, it is not a definitive test; failing an FDR test does not necessarily invalidates the findings, and passing the FDR correction does not guarantee that the finding is significant.

# Reference
> [1] RDocumentation. p.adjust. https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/p.adjust  
> [2] Zach. [A Guide to the Benjamini-Hochberg Procedure.](
https://www.statology.org/benjamini-hochberg-procedure/#:~:text=Suppose%20researchers%20are%20willing%20to,%3D%20rank%20of%20p%2Dvalue.) 2020.