## Workflow
[X] create an issue to be added to the BCB420 repository   
[X] set up the main page for my personal wiki   
[X] start wiki entries for Account Set Up (this activity) and Studying for Quiz   
[X] download docker https://www.docker.com/products/docker-desktop/    
-> downloaded the Mac silicone version on desktop & logged in using GitHub account   
[] create new image and container using the BCB420 dockerfile https://hub.docker.com/repository/docker/risserlin/bcb420-base-image    
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64
```