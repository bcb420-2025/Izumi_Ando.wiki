## Chapter 2 : Installing R and RStudio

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