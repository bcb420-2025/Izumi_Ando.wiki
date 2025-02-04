## Normalization
* normalization is done to control variation caused by technical details
* take note of the differences in each sample (techniques, who handled the data)
* cell lines can reduce the amount of biological differences compared to using samples from different patients in the same state

### Methods
* RPKM, FPKM
* sometimes done by distribution (normal, bimodal, poisson, power log), your dataset will probably mimic one of these
* common methods are different per data type!
* for microsrray: quantile normalization is common
* for RNA seq: trimmed mean of m-values (TMM), relative log expression (RLE)
* TMM: implemented in `edgeR`, compares btwn samples
* RLE: implemented in `DESeq`, compared btwn genes
* **Question** : in the video, there are a few distributions being shown, what are the x and y axes for these?
* **Question**: what is an MA plot?

## Normalizing Our Dataset
* if you have an ensemble ID, you can tell between a gene or sample by checking if they have a "G"
* remove low counts (different ways / rules to do this)
* if you are going to use `edgeR`'s rule for removing genes that are not expressed by all members of a group (ex: control), make sure you are defining your groups clearly
* check the differences in the distribution of your data (density) before and after removing low counts
* you need to tell `edgeR` your groups to do certain computations related to normalization


