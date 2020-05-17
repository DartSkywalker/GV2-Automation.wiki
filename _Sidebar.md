# Docker Installation Guideline - Windows

1. **The first thing to do is to make sure that Docker is installed and ready for running. Follow the next steps:** 

    1.1 Go to https://hub.docker.com.

    1.2 Register an account and download Docker Desktop app. 

    1.3 Install the app with all the default parameters. 

    1.4 Double click on Docker Desktop icon in your Desktop to start the first initialization and wait for the app to get completely launched. 

    1.5 Launch CMD and execute `docker --version` to make sure that Docker is installed and ready for running.

2. **Once Docker is ready, we can start with containers:**

    2.1 Download docker-compose.yml file from `//134.132.239.53/Installers/GeoViewer/Docker`.

    2.2 Open CMD and navigate to a folder where you saved `docker-compose.yml` file. 

    2.3 Execute `docker-compose up` from this folder and wait until images are pulled. When new strings starting with seissrv_1 and frontend_1 are observed, it means that containers are running, minimize this CMD window. 
  
    2.4 Open another CMD window and use `docker ps` to list running containers. Make sure that there are two containers named `geo_guide_fronted_1` and `geo_guide_seissrv_1` and their status in UP. 

    2.5 If there were no errors during the previous steps, GeoViewer should be available with any Browser using the next local address - `localhost:4200`

3. **If there were no errors during the previous steps, GeoViewer should be available with any Browser using the next local address - `localhost:4200`**