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
Pac1 cells treated with control siRNA (control group) and siRNA targeting SF3B1.    
Other experimental conditions: exposed to 1% O2 for 8 hours.    

### Notes:
* 