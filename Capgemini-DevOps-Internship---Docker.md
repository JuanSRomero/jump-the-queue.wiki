# DOCKERIZING JUMP THE QUEUE 
This part was my first ever interaction with Docker, where I learned to Dockerize images of different programming languages, like angular and java.
## DOCKERIZE FRONTEND
First we need to create the Dockerfile in the angular folder, this will be needed to create the first image of frontend.
For this particular case we will use the yarn package manager and nginx as reverseproxy.
Other than using the yarn package manager, the implementation was quite similar as the other project I dockerized, Angular tour of heroes.
### Code
```
FROM node:12-alpine as node
LABEL name="frontend"
```

## DOCKERIZE BACKEND
This one was quite a bit more complicated.
First, it was necessary to copy all of the files inside the folder "jtqj" to the working directory "app".
Then we can run a mvn clean install, this will generate the .war with all the files needed.
Lastly, to be able to deploy it I used the adoptopenjdk. This way you can launch the generated war using the "-jar" command on the ENTRYPOINT, at first I used CMD, but my tutor explained to me that in this cases is better to use ENTRYPOINT. 
After that, I specified the file to launch and exposed it on the port 8081. _Important: you have to specify where the .war is situated after you copy it.
## REVERSE PROXY
Inside the nginx folder I created 2 files, the Dockerfile and the nignx.conf, the Dockerfile was quite simple, as just was needed to pull the nginx version, in this case: nginx:1.20-alpine.
The complicated part came with the nginx.conf where I redirected the incoming requests to "/" to the proxy_pass "http://front:80/" and the ones for "api" to "http://back:8081/jumpthequeue/services/rest" this route can be found on the angular folder inside the production enviroment.
## DOCKER COMPOSE
I created the file "docker-compose.yml" to be able to build all the containers at the same time.
It was needed to specify the image needed to deploy the containers, where to find these Dockerfiles for each of the services created: back, front and reverse-proxy. I also stablished a network so that the different containers can communicate with each other, called local_test, and it was type bridge.
For the reverse proxy it was also needed  to specify the port where it displays and which containers it links, in this case the ones called 'back' and 'front'.
### Reverse proxy commit: 
* Removed the ports from the back and front services in the docker-compose.yml
* Fixed the proxy_pass https from backend so that it can properly launch
