## Chapter 2 : Installing R and RStudio
⏰ estimated time for completion : actual time taken - 30 mins : 50 mins

* skipped the first few tasks because R, RStudio, and Docker are all installed on my machine
### Task 4 & 5
**Workflow Code**
```
docker run -e PASSWORD=izumita -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64
# opened RStudio on http://localhost:8787/ (acc: rstudio, psw: izumita)
```

**Workflow Notes**
* [Docker documentation on accessing local files from containers](https://docs.docker.com/get-started/docker-concepts/running-containers/sharing-local-files/) : from what I understand, when you use `-v /HOST/PATH:/CONTAINER/PATH` the container will have access to `/HOST/PATH` which in my case would be my entire local machine since I ran the docker in my home directory
* created an R notebook through the RStudio window opened through the docker and was able to access it locally as well!
* [R Notebook on GitHub](https://github.com/bcb420-2025/Izumi_Ando/blob/main/course_prep/task4.Rmd)

## Chapter 3 : Set up R
⏰ estimated time for completion : actual time taken - 30 mins : 25 mins

* function `ls("package")` lists all the functions in a package, `list.files` lists all the files in the working directory like the `ls` command in unix
* however, `ls()` lists everything in the current R environment! (variables, dataframes etc)
* `rm(item)` will remove item from the R environment (not a file)
* it is generally good practice not to save workspaces because corruptions are hard to debug
* instead, write up scripts that make it easy to recreate environments so you can easily execute and get back to where you were

### Task 6 - Git
* set up a new version control project `R_Exercise-BasicSetup` & walked through it
* learned how to export Rhistory from the upper right panel! you can also run previous lines of commands through the history tab
* opening a file and a project are two different things!

### Task 7 - Working Directory
Ran the following in the console
```
> getwd()
[1] "/Users/izumiando/Documents/BCB420/R_Exercise-BasicSetup"
> setwd("~")
> getwd()
[1] "/Users/izumiando"
> setwd("Documents/BCB420")
```

### Task 8 - .Rprofile
* looked up `Startup` in help documentation, explains how projects are set up when they are started up
* viewed the `.Rprofile` file in the `R_Exercise-BasicSetup` R project, contents pasted below

```
# .Rprofile
# This script is executed during startup

# define init function
init <- function() {
    # when executed, run the .init.R script
    source(".init.R")
}

# welcome user and prompt to execute init() function
cat("\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n\n")
cat("    =================")
cat("\n\n")
cat("        WELCOME !\n")
cat("\n")
cat("  Type  'init()'  to begin\n\n")
cat("\n")
cat("    =================")
cat("\n\n")
```

## Chapter 4 : Console, Scripts, and Notebooks
⏰ estimated time for completion : actual time taken - 15 mins : 3 mins

* overview of console & notebooks, advantages of using these. nothing new.

## Chapter 5 : Getting Help for R
⏰ estimated time for completion : actual time taken - 15 mins : 14 mins

* there are many resources within R and also on the internet to take advantage of

### Task 9 - R help
* `help(item)` = `?item` : they pull up help documentation for a function or operation
* `?` also works on operators, ex: `?"%in%"`
* `??item` : helps you find things that are close to it, for example when `?item` does not yield results
* `apropos("word")` : returns all functions that contain the string "word", you can also use regex "^word" returns functions that start with "word", "word$" will return all functions that end with "word"

### Task 10 - reproducible example
Notes from resources : [How to write a reporducible example](http://adv-r.had.co.nz/Reproducibility.html) and [stack overflow thread on minimal reproducible examples (MREs)](https://stackoverflow.com/questions/5963269/how-to-make-a-great-r-reproducible-example)
* use `dput(data)` this converts `data` into a reproducible script which you can include in what you are sharing
* use minimal datasets, runnable code, and necessary settings for environment (such as `sessionInfo()` or `seed`)

## Chapter 6 : Basics of R syntax
⏰ estimated time for completion : actual time taken - 10 mins : X mins