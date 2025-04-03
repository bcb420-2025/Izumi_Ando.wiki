# Overview
* Estimate of total amount of time this assignment is going to take⏰: 

# Day 1 - April 1st, 2025

Estimate time to completion: 3 hours - took 2.25 hours

## Workflow
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64
```
* Got feedback from TA to reduce the coverage of the previous assignment and hide some of the code. Found out that you can hide the contents and outputs of a code block with `include = FALSE` in the code chunk header.
* Initially, I couldn't get GSEA to run, it would keep on erroring. At first I thought it might be an issue with the `gmt` file because that is what I struggled with in the `GSEA` assignment but after inspecting my ranked list, I realized that the gene names were omitted. I fixed my R code to change this. (see below)

```R
# before: did not include gene names
ranked_list <- 
  -log10(qlf_output_hits_table$FDR) * sign(qlf_output_hits_table$logFC)
names(ranked_list) <- rownames(ranked_list)
ranked_list <- sort(ranked_list, decreasing = TRUE)

# after: includes gene names
ranked_list <- 
  -log10(qlf_output_hits_table$FDR) * sign(qlf_output_hits_table$logFC)
names(ranked_list) <- rownames(qlf_output_hits_table)
ranked_list <- sort(ranked_list, decreasing = TRUE)
```
