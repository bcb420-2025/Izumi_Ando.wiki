## Lecture 10 Recap and GSEA
* even if the density plot looks the same the box plots could look different - this is why different visualizations are important
* remember we need to make sure our data follows the assumptions of the tool we are using (ex. `edgeR` assumes a negative binomial distribution, we checked this with the mean-variance plot)          
===========        
* `GSEA` is used for non-thresholded analysis - originally dev for microarray data, we need to do calculate the rank by `rank = -log10(p-value)*sign(logFC)` do NOT let GSEA calculate the rank for you
* `GSEA` is much much more more cited than the other tools
* it calculates the "enrichment score" and a p-value (slides contain more details about how this is done)
* if you increase number of permutations, you can stabalize p-values
* something about genesets ... come back to this (slide 28) - use your own gene sets, Bader lab genesets
* download Bader Lab genesets via link through R (slide 30)
* do not use R implementation for GSEA because it is old, use the Java pacakge. there is a new Docker image that contains this.

## Lecture 11 - Cytoscape p1 & 2
* networks are powerful : reduce complexity, more efficient than tables, data integration, intuitive visualization
* possible to detect protein complexes from protein-protein networks
* `cytoscape` is not specific to bioinformatics but is mostly used for it, lots of apps, possible to automate as well
* interface overview starting around 3:30 in p2
* different types of networks, different visualizations
* we will use enrichmentmap app within cytoscape

## Lecture 11 - Enrichment Map
* "you only have to do one in the assignment" - what does this mean
* `Enrichment Map` is a Cytoscape app that translates enrichments results from different tools into a network (nodes = gene sets, edges = genes in common so the thicker the line the more genes)
* takes enrichment map file with gene sets (gmt file is optional)
* look at slide 6 for the math behind each metric (similarity coefficient, jaccard coefficient, overlap)
* you can map the significance to the size of the node, play around with what you can do
