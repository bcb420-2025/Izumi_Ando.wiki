## Day 1 - Feb 7th, 2025 
Approach: just start the assignment, see how far you get to gage how much time things take, which parts you get stuck on.

⏰ : 23:15~24:16

### Workflow
Read through the assignment instructions, reviewed week 4 "Get the Data" lecture and got to the point of downloading the data.

```
# within the BCB420 docker container

installed.packages()
# installing GEOquery bc is was not installed
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("GEOquery")

library("GEOquery")

# getting the GEO description
geoID <- "GSE201427"
# figure out a way to access the cache data if available 
gse <- GEOquery::getGEO(geoID, GSEMatrix=FALSE)
# gse@header$summary
suppFiles <- GEOquery::getGEOSuppFiles(geoID, fetch_files=FALSE)
# we can see that there is only one file available (from the env tab)
dataFile <- suppFiles$fname[1]

# only downloading dataset if it is not available
dir <- file.path(getwd())
dataFilePath <- file.path(dir, geoID, dataFile)
if(!file.exists(dataFilePath)){
  dataFileDownload <- GEOquery::getGEOSuppFiles(geoID, 
                                                filter_regex = dataFile, 
                                                baseDir = dir, 
                                                fetch_files = TRUE)
}

# reading in the data
panc1Data <- read.table(dataFilePath, header = TRUE, check.names = TRUE)
dim(panc1Data)
```
### Next Steps
* idetify information you need from the publication (probably want a figure if possible)
* read the associated publication in detail -> write a rationale for the experiement you want to focus on
* make a summary of the data using grave accents
* clean or remove outliers, make sure to clarify your rationale for this step as well
* review lecture on normalization, decide which method to use
* normalize data
* put together rough draft of the report
* make a list of next to do's

## Day 3 - Feb 10th, 2025
**Selected Experiment**:
Pac1 cells treated with control siRNA (control group) and siRNA targeting SF3B1 (to knock out SF3B1).    
Other experimental conditions: exposed to hypoxic conditions (1% O2) for 8 hours.   
* The purpose of this experiment was to study the differences in gene expression related to HIF-1 with and without the presence of SF3B1

**Notes from Associated Publication**     
[PMID: 36001976](https://pubmed.ncbi.nlm.nih.gov/36001976/)
* SF3B1 is a splicing factor
* Mutations in SF3B1 frequently occur in multiple types of cancer
* These mutations can drive tumor progression by activating cryptic splice sites in multiple genes
* **Main Argument**: "SF3B1 is a HIF-1 (hypoxia inducible factor) target gene that positively regulates HIF-1 complex pathway activity"
* **Why this is important**: this could be a "potential explanation for the link between high SF3B1 expression and aggressiveness of solid tumors"
* hypoxia : low levels of oxygen in tissue
* **Hypothesis for SF3B1's contribution to tumor progression**: Upregulation of wild-type SF3B1 in tumors allows for adaptation to hypoxia. (Because, in the heart, overexpression of SF3B1 is induced by hypoxia and solid cancers are poorly oxygenated.)
* Quote about my dataset: "Differential RNA-seq in PANC1 cells further enabled us to define a subset of 86 of 192 direct HIF1a target genes (with HIF1a ChIP peaks within a 3 kb distance) that are dependent on SF3B1 for transcriptional upregulation upon hypoxia (Figure 3F)."

<img width="323" alt="Figure3F" src="https://github.com/user-attachments/assets/e7fcac33-2c65-4453-8474-d06adea74ea4" />
**Figure 3F from the publication**      


**Questions**    
* what is the HIF-1 complex pathway
* how is the effect of SF3B1 on the HIF-1 pathway related to tumor progression
