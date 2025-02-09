Nick Helped

## Build Documentation

## Sources used:
https://github.com/linuxserver/docker-heimdall |
https://docs.photoprism.app/getting-started/docker-compose/

### PhotoPrism install:
Go to the source page for PhotoPrism and follow the steps there. :[PhotoPrism](https://docs.photoprism.app/getting-started/docker-compose/)
> 1. use the Linux tab for you install
> 2. Run the command: wget https://d1.photoprism.app/docker/compose.yaml
> 3. To start application run: docker compose up -d
> 4. your application will be hosted on port 2342, Feel free to change this in the config file by changing the host port from 2342 to the desired port.
> 5. after navigating to your application within a web browser add photos to the web server by clicking the three dots in the top right hand corner.
> 6.  then navigate to the icon that resembles a cloud and click on that to open a prompt with an upload button.
> 7. click on the upload button and select the desired photos from your file explorer.
> 8. done! you now have photos hosted on your PhotoPrism site.

### Heimdall Install:
Navigate to the GitHub Repository for Heimdall: [Heimdall](https://github.com/linuxserver/docker-heimdall)
> 1. scroll down to the README section and to the Linux Install section
> 2. Within your docker machine create a new directory using the following command: sudo mkdir Heimdall
> 3. Find the Docker Compose section and copy the information into a new .yml file with in your Heimdall directory
> 4. I recommend changing the host port on this file, nano into the docker-compose.yml file and navigate to the port section and change the first 80 to be 8008 instead. DO NOT CHANGE THE SECOND 80!
> 5. save the file.
> 6. Now to start the application run the command: docker compose up -d
> 7. navigate to your Heimdall dashboard via the port 8008 on your browser
> 8. now to add our first application, click the "Add an application here" button.
> 9. Fill in the proper information, such as name and URL. Heimdall sees all and should recognize PhotoPrism after you type the name in and should populate the rest of the information for you.
> 10. click save and refresh the page and you should see the new application short cut.


2.  A demo video that shows your dockerized application running and accessible via a client system like mgmt01 or wks01 ([Sample Deliverable Video](https://drive.google.com/file/d/1y0zFqpRDh5csbTMghFXnhUjj98EYAgaU/view?usp=sharing)).  Provide a Google Drive link.