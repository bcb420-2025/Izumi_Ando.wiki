## Impact of outdated gene annotations on pathway enrichment analysis  
demonstrates that using outdated gene annotations in pathway enrichment seriously undermines the results of genomic studies—most papers in 2015 relied on tools that were years out of date  

### Citation  
Wadi, L., Meyer, M., Weiser, J., Stein, L. D., & Reimand, J. (2016). Impact of outdated gene annotations on pathway enrichment analysis. *Nature Methods*, 13(9), 705–706. https://doi.org/10.1038/nmeth.3963  

### Notes  

#### outdated tools are the norm  
- analysis of 3,879 publications from 2015 showed 67% cited enrichment tools using gene annotations more than 5 years out of date  
- DAVID, still widely used, hadn’t updated annotations since 2010 at the time—captured only ~20–26% of the results available using 2016 annotations  
- total number of GO biological processes nearly doubled from 2009 to 2016 (6,509 → 14,735); Reactome also saw large growth  

#### consequences for pathway analysis  
- outdated annotations miss clinically relevant pathways—e.g. in glioblastoma, 3/4 of enriched pathways (including 13 actionable ones) were missed using 2010 annotations  
- loss of enrichment wasn't just due to new terms but also to outdated or low-quality annotations (e.g. high reliance on IEA rather than curated entries)  
- 12% of HGNC symbols from 2015 couldn't be mapped to 2009 identifiers—affecting less-characterized genes the most  

#### annotation quality is improving  
- GO and Reactome are becoming more detailed and better curated:  
  - median number of annotations per gene increased from 16 to 29  
  - curated Reactome coverage rose from 15% to 42% of protein-coding genes  
  - IEA (low-confidence) dropped from 37% to 14%  

#### practical takeaways  
- outdated tools skew both discovery and interpretation—risk of overlooking real biology or drawing incorrect conclusions  
- recommend using tools with regular updates and explicit versioning (e.g. g:Profiler syncs quarterly with Ensembl and archives older versions)  
- encourage documenting annotation versions in methods sections for transparency and reproducibility  
- this paper makes a strong case for re-analyzing past data with current annotations—could lead to new findings from old datasets  
