
## Toward a gold standard for benchmarking gene set enrichment analysis  
they're trying to make benchmarking gsea methods more fair and reproducible, instead of relying on sketchy custom test cases or biased evaluations  

### Citation  
Geistlinger, L., Csaba, G., Santarelli, M., Ramos, M., Schiffer, L., Turaga, N., ... & Waldron, L. (2021). Toward a gold standard for benchmarking gene set enrichment analysis. *Briefings in Bioinformatics*, 22(1), 545–556. https://doi.org/10.1093/bib/bbz158  

### Notes  

- built a benchmark panel of 75 datasets (42 microarray + 33 rnaseq) across 42 diseases  
- used malacards + geneanalytics to get “ground truth” gene sets for each disease  
- this is actually cool: they don’t just say “this method worked” but measure how well each gsea method recovers disease-relevant pathways  
- ORA, GSEA, PADOG, CAMERA, ROAST, GSVA, etc. all tested  
- weird how much variation there is in what gets called “significant”—depends a *lot* on the null hypothesis used (competitive vs self-contained)  
- runtime + RNA-seq compatibility compared too  
- found that some older microarray methods can still work fine on rnaseq data if you pre-process right (e.g. vst or voom)  
- padog and gsva did well for finding relevant processes  
- they use a relevance score X that weights gene sets based on how high they show up in the EA ranking and how important they are for the disease  
- like that they didn't default to just AUC or cor, but made a metric that actually makes sense for this usecase  
- also tried running all methods on randomized data to estimate type I error (false pos)  
- oh and they checked how sensitive methods are to gene set size by feeding in random sets of various lengths  
- overall, very thorough. i could see myself reusing the compendium or at least the benchmarking logic  
