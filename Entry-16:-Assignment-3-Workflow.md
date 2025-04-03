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

### EnrichmentMap in Cytoscape
Writing out the steps I took because they were not obvious.      
* Installed `Cytoscape` v3.10.3 for MacOS, `EnrichmentMap` v3.5.0 from the website.
* Opened the Cytoscape app, opened EnrichmentMap from the "Apps" section in the menu at the top.
* Opened the data input panel.
* Input and parameters as shown in the screenshot of the EnrichmentMap input page below.
![image](https://github.com/user-attachments/assets/6d1f0fdc-2b3c-497b-b5ae-5fa9c0adcf21)       
* Selecting cluster `cmd` + `click` + `drag`
* In the "Style" panel, I set the mapping variable to "NES", and it was very apparent that the majority of the gene sets were down enriched (there was only one visible node that had a strong, positive NES value). A screenshot of this initial network is below.
![image](https://github.com/user-attachments/assets/067fc0ec-27f5-4ef9-9ae2-5cd70f19f5a7)       
* The single positively enriched node was the "HALLMARK_TNFA_SIGNALING_VIANFKB"
* Installed `AutoAnnotate` app v1.5.2
* Did the annotations with the default parameters but the labels overlapped so I ran it a second time 
* Installed `yFiles Layout Algorithms` app v1.1.5

