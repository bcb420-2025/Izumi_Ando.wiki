## Workflow
[X] create an issue to be added to the BCB420 repository   
[X] set up the main page for my personal wiki   
[X] start wiki entries for Account Set Up (this activity) and Studying for Quiz   
[X] download docker https://www.docker.com/products/docker-desktop/    
-> downloaded the Mac silicone version on desktop & logged in using GitHub account   
[X] create new image and container using the BCB420 dockerfile https://hub.docker.com/repository/docker/risserlin/bcb420-base-image    
```
docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64
```
### Output from the last step
```
izumiando@Izumis-MacBook-Pro ~ % docker run -e PASSWORD=changeit  -v "$(pwd)":/home/rstudio/projects -p 8787:8787 risserlin/bcb420-base-image:winter2025-arm64
[s6-init] making user provided files available at /var/run/s6/etc...exited 0.
[s6-init] ensuring user provided files have correct perms...exited 0.
[fix-attrs.d] applying ownership & permissions fixes...
[fix-attrs.d] done.
[cont-init.d] executing container initialization scripts...
[cont-init.d] 01_set_env: executing... 
skipping /var/run/s6/container_environment/HOME
skipping /var/run/s6/container_environment/PASSWORD
skipping /var/run/s6/container_environment/RSTUDIO_VERSION
[cont-init.d] 01_set_env: exited 0.
[cont-init.d] 02_userconf: executing... 
[cont-init.d] 02_userconf: exited 0.
[cont-init.d] done.
[services.d] starting services
[services.d] done.
```

From there I opened `http://localhost:8787/` on my browser which took me to a log in screen (user: rstudio, psw: changeit) leading me to RStudio.

<img width="1352" alt="Screenshot 2025-01-07 at 4 46 53 PM" src="https://github.com/user-attachments/assets/57b6f786-ae45-4f27-813c-489b6900d4ce" />