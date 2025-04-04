## Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2  
introduces DESeq2’s framework for differential analysis of RNA-seq data using shrinkage estimators for both dispersion and log fold change  

### Citation  
Love, M. I., Huber, W., & Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology*, 15, 550. https://doi.org/10.1186/s13059-014-0550-8  

### Notes  

#### statistical core  
- uses negative binomial model like edgeR, but focuses on improved estimation of dispersion and fold change  
- dispersion is estimated with maximum likelihood and then shrunk toward a trend line to stabilize inference for low-count genes  
- introduces **empirical Bayes shrinkage** for log fold changes → reduces noise in genes with low counts or high variability  
- hypothesis tests can include a threshold on log2 fold change, not just null of zero → more biologically meaningful  

#### normalization + transformation  
- normalization via *size factors* calculated from median-of-ratios method (robust to gene-specific expression changes)  
- includes **rlog** and **vst** transformations for visualization and clustering—variance stabilizing on log scale  

#### experimental design  
- full GLM framework supports multi-factor designs, interactions, and batch effects  
- contrast specification is intuitive—easy to extract group comparisons from complex models  

#### practical strengths  
- default settings generally produce reliable results  
- less sensitive to outliers compared to simple logFC + p-value filtering  
- better FDR control in small-n scenarios than some earlier tools  

#### overall  
- became a standard because of how robust and easy it is to use  
- strong defaults, clear output, and good documentation → great for reproducible workflows  
- still widely used and often preferred when working with human or complex RNA-seq datasets  