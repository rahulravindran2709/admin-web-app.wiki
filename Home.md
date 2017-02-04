#React based web application with nginx integrated all done through the docker compose tool.

This is my attempt at trying to learn to create multiple docker containers and share data among them.
In docker compose , each container is known as a service which is described by the docker-compose.yaml file.
In this application, we have 2 folders , each having its own Dockerfile. The first one admin-client is basically our front end app written in react and built using web pack. This container essentially pulls the source from the host directory and builds the bundle.js inside the container. Once the bundle.js is created , it is moved to a docker volume called "static". I created this volume so that the files will be available to the next container in the chain.
The second container  here is the nginx box which is currently a simple static web server. We will mount the docker volume static created above into this container and ask nginx to serve it at a specified http port.


#Commands


Its easy, we just need to run the following command
         docker-compose up -d

This will build the docker images using the respective docker files and spin up containers
In our case we will have one running container for the nginx service while  the first one will be discarded , as there is no need to leave that one running in production mode.


#Limitations
Currently the hot module reloading (web pack dev server) feature won't be working and app is configured only for production mode. Trying to do this going forward.


#Resources
- https://docs.docker.com/compose/compose-file/
- https://www.linux.com/learn/docker-volumes-and-networks-compose



