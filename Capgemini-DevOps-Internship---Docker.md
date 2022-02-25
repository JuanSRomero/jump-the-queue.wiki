# DOCKERIZING JUMP THE QUEUE 
This part was my first ever interaction with Docker, where I learned to Dockerize images of different programming languages, like angular and java.
## DOCKERIZE FRONTEND
First we need to create the Dockerfile in the angular folder, this will be needed to create the first image of frontend.
For this particular case we will use the yarn package manager and nginx as reverseproxy.
Other than using the yarn package manager, the implementation was quite similar as the other project I dockerized, Angular tour of heroes.
### Code
```
#Stage 1
FROM node:12-alpine as node
LABEL name="frontend"
```
First I declared that this was the stage 1, the node js version I used was the 12-alpine, which is a lighter version of the 12 version. 
```
RUN mkdir -p /app
WORKDIR /app
```
I created a directory for the docker image to work in, and stablished it as the work directory, that means all the rest of commands will be the default location.
```
COPY package*.json /app
```
Next is needed to install the npm packages, but before we can do that is needed to copy the contents of the package.json (and possible package-lock.json, thats why I used the asterisk even though is not needed in this case) to ensure all the dependencies are installed.
```
RUN npm install yarn
RUN yarn install
```
Usually this step wouldn't be necessary and you could just run a npm install comand, but I used the yarn package manager because in this case was not working so had to come with a solution.
```
COPY . /app
RUN yarn build --configuration production
```
Next I copied the rest of the files inside the folder to the working folder. And finally I used the yarn build with the production flag so that it uses the production enviroment.
```
FROM nginx:1.20-alpine
COPY --from=node /app/dist/angular /usr/share/nginx/html
```
Finally I used the reverse proxy nginx to be able to show the content of this image once I build the container.

## DOCKERIZE BACKEND
This one was quite a bit more complicated because being my first java docker image I had to learn how a java image was created.
```
#Stage 1
FROM maven:3.8.4-openjdk-11 as build
RUN mkdir -p /app
WORKDIR /app
```
In this case I used the maven:3.8.4-openjdk version and called it build, and just as in the angular case I created a working directory called app for the subsequent commands.

```
COPY jtqj/ /app
RUN mvn clean install
```
Secondly, it was necessary to copy all of the files inside the folder "jtqj" to the working directory "app".
Then we can run the mvn clean install, this will generate the .war with all the files needed.
```
#Stage 2 Deploy
FROM adoptopenjdk/openjdk11:jre-11.0.11_9-alpine
WORKDIR /app
COPY --from=build /app/server/target/jtqj-server-bootified.war /app/
```
Lastly, to be able to deploy it in the second stage I used the adoptopenjdk. I copied the .war file created on the previous step (located inside the path specified) to the working directory app.
```
ENTRYPOINT ["java","-jar", "/app/jtqj-server-bootified.war"]
EXPOSE 8081
```
This way you can launch the generated .war using the "-jar" command on the ENTRYPOINT, at first I used CMD, but my tutor explained to me that in this cases is better to use ENTRYPOINT because I wanted to the define the container with the specific executable. 
After that, I specified the file to launch and exposed it on the port 8081. *Important: you have to specify the path of the .war after you copy it.

## REVERSE PROXY
Inside the nginx folder I created 2 files, [the Dockerfile](https://github.com/JuanSRomero/jump-the-queue/blob/main/nginx/Dockerfile "Dockerfile") and the [nignx.conf](https://github.com/JuanSRomero/jump-the-queue/blob/main/nginx/nignx.conf "nignx.conf"), the Dockerfile was quite simple, as just was needed to pull the nginx version, in this case: nginx:1.20-alpine.
The complicated part came with the nginx.conf where I redirected the incoming requests to "/" to the proxy_pass "front:80/" and the ones for "/api" to "back:8081/jumpthequeue/services/rest" this route can be found on the angular folder inside the production enviroment.

## DOCKER COMPOSE
I created the file "docker-compose.yml" to be able to build all the containers at the same time.
```
version: "3.9"
services: 
```
The services will be:
```
  front:
    container_name: frontend
    image: jtqfrontend
    build: angular/
    ports: 
      - "80:80"
    networks: 
      - local_test
```
For the angular part
```
back:
    container_name: backend
    image: jtqbackend
    build: java/
    networks: 
      - local_test
```
For the java part.
And
```
reverseproxy:
    container_name: reverse_proxy
    image: reverseproxy
    build: nginx/
    ports:
     - 80:80
    links: 
     - front
     - back
    networks: 
     - local_test
```
For the reverse proxy.

```
networks:
  local_test: 
    driver: bridge
```
I also stablished a network so that the different containers can communicate with each other, called local_test, and it was type bridge.
For each of the services was needed to specify how the image would be called and what was the path to each of the Dockerfiles. For the front services was needed to specify in which port it was shown, so obviously for the reverse proxy it was also needed  to specify the port where it displays and which services it links, in this case the ones called 'back' and 'front'.

##Commits
### Reverse proxy commit: 
* Removed the ports from the back and front services in the docker-compose.yml
* Fixed the proxy_pass https from backend so that it can properly launch
