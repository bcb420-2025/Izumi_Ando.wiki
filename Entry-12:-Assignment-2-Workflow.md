# Overview
* Estimate of total amount of time this assignment is going to take⏰: 15 hours

# Day 1 - March 9th, 2025
## Objectives
* Create the outline of the final submission document ✅
* Load in the data from Assignment 1 ✅ - 30 mins
* Finish first run of DE section (all the computation minus the interpretation & writing & plot organizing) ✅ - 1.75 hours

Estimate time to completion: 3 hours - took 2.25 hours

# Notes on the environment
* Everything was created using the BCB420 docker environment

## Loading in data from A1
* took necessary code blocks from A1 submission file
* noticed a typo in the code block looking for replicate data (using the `length` function instead of `nrow`) which was displaying wrong data so fixed that. (below)
```R
# checking for rows with the same read values by viewing data from both ends
duplicates <- duplicated(filtered_panc1_data) | duplicated(filtered_panc1_data, 
                                                           fromLast = TRUE)
num_dups <- nrow(filtered_panc1_data[duplicates, ]) # this was previously using length()

# checking for rows with the same gene names
# geneCol is a list of HUGO symbols from the previous section
num_dup_genes <- length(unique(geneCol)) - length(geneCol)

cat("There are", num_dups, "rows with the same read values and", num_dup_genes, 
    "rows with the same gene name.")
```
* I will still need to add text to explain each step, in less detail compared to A1 obviously but with some plots and explanations as to what is going on

## Differential Expression Analysis
* my model only includes 1 factor because there is only one variable in my dataset (siCtrl and siSF3B1)
* I referred to Lecture 7 Differential Analysis to use `edgeR`'s tools
* It took me some time to figure out the difference between the `group`, `coef`, and `design` arguments used in `edgeR`'s function but I realized that my variables from A1 were referring to slightly different things than the lecture example as I had modified the data to better fit my use case. I realized that `group` referred to the actual groupings, `design` referred to the model, and `coef` should refer to the column name of the factor in the model.
```R
samples_type_mod <- samples_type[-c(1, 2),]
model_design <- model.matrix(~samples_type_mod$`siRNA Treatment`)
data <- edgeR::DGEList(counts=normalized_counts, 
                       group=samples_type_mod$`siRNA Treatment`)
normalized_counts <- edgeR::estimateDisp(data, design=model_design)
fit <- edgeR::glmQLFit(data, design=model_design)
qlf.siCtrl_vs_siSF3B1 <- edgeR::glmQLFTest(fit, coef="samples_type_mod$`siRNA Treatment`siSF3B1")
```
* Interestingly, my hit rate for the p-value threshold and correction threshold were very high. Will need to do some analysis to figure out why my hit rate is so much higher than the lecture example.
```R
nrow(normalized_counts) # returned 12909
length(which(qlf_output_hits$table$PValue < 0.05)) # returned 8710
length(which(qlf_output_hits$table$FDR < 0.05)) # returned 8293
```
![Inital Heatmap](https://github.com/user-attachments/assets/8941a80e-d5d2-45f5-8203-abfd7abd6fbe)
**First try of the heatmap**

# Day 2 - March 11th, 2025
## Objectives
* Do the ORA journal assignment - expected 1 hour
* Do the ORA for A2 - expected 2 hours
* Examine the DE data with volcano plot
* Figure out what thresholds to use
* Write out Data overview text - expected 1 hour
* 

