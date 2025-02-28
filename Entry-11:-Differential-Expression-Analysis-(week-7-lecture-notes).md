Just my notes from the BCB420 lectures provided for week 7.

## Differential Expression

### Packages
* many packages available, some are specific to certain types of data. for DE in bulk RNAseq, `edgeR` or `DeSeq2` is good. 
* `limma` : originally for microarrays, updated to also include RNAseq but better for microarray
* `edgeR` : specialized for bulk RNAseq, contains multiple methods for DE, with similar general linear methods (similar to limma) using **neg binomial model**.
* `DeSeq2` : details same as edgeR, has different tests
* `surrat` : for scRNAseq

### Linear Models
* Linear models "describe a continuous response variable as a function of one or more predictor variables"
* linear regression is a type of linear model that fits a line to a set of data points

### Correction
* refers to **multiple hypothesis testing**
* controls for false discovery rate which increases as you conduct more tests
* methods: Bonferonni (thought to be overly stringent, p-values mult by number of comparisons), Benjamini-Hochberg, Benjamini-Yekutieli
* any of them are stringent

### Some analysis you could do
* MDS Plot (last part of assignment 1) : you could change the colors (groupings) by assigning it based on a different attribute of the data, if available. different attribute groupings might show better separation.

### Example from limma
Note that you should not be using `limma` but this is used as an example to explain linear models. A similar procedure is provided in the week 6 lecture using `edgeR`. (specific code available in the slides)

1. `model.matrix` : models your data (based on the input variable) in the format of a matrix
2. load in data and make expression matrix with `ExpressionSet`
3. fit the model 
4. use e-based function to calculate differential expression

* think about the appropriate adjustment method, in the example BH is used

### What to do if p-value filtering / correction yields no results
* one thing you could do is chaning the model by adding a new factor (for example, tumor type and patient)
* ❓: what do you do if you do not have more factors? - maybe try different models, `edgeR` has multiple models available (below)

### Other
* you can comparing the results for two different models (not req for A2), go back to lecture around 33min point

### EdgeR
from 35 min point
* different models available for DE: `exactTest` (for data with one factor), `glmQLFTest`Quasi likelihood (for complicated models, highly recommended for bulk RNA seq), `glmLRTest` likelihood ratio test (for experiments with limited samples) - all of these would work for my dataset
* you do not need to write out correction method for this package

## Heatmaps
* many packages available : `pheatmap`, `ComplexHeatmap` (recommended by Prof, easy to add annoations, good documentations), `Heatmap`

**Steps**
* create a matrix to create the heatmap with
* usually there is clustering that happens in the functions to optimize distance between similar values
* need to scale your data to see differences (we basically normalize again), relatively high values will be positive, relatively low numbers will be negative
* you can subset you data by p-value
* add annotation to data to see relationship with patterns & characterisitcs
* the dendogram clustering can be turned off and you can reorder if you think that will give meaningful insight

## Annotation Datasets
* datasets/databases that help characterize data

**Things to not about annotation sources**     
* where did it come from? (does it have a primary publicaiton, is it from a consortium etc)
* how and how often is it released? - important to know when identifier matching isn't working, you can use to rematch with updated identifiers
* is it versioned?
* if you use an old annotation dataset, you could lose a lot of information - see how little yellow and how much purple there is     

![image](https://github.com/user-attachments/assets/22a6f6cd-63ed-4bea-8580-3ee4f9562c7a)

**example figure from the "Lecture 7 Annotation Datasets" slides, source unknown**

* GMT file format is used by a lot of software
* it was defined by GSEA but that tool is now kinda old. you can make your own GMT file with up to date data.
* not a matrix, it is a list of lists


