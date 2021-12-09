# ## ### DOCKERIZING JUMP THE QUEUE 
## DOCKER FRONTEND
First we need to create the Dockerfile in the angular folder, this will be needed to create the first image of frontend.
For this particular case we will use the yarn package manager and nginx as reverseproxy.
Other than using the yarn package manager, the implementation was quite similar as the other project I dockerized, Angular tour of heroes.

## DOCKER BACKEND
This one was quite a bit more complicated.
First, it was necessary to copy all of the files inside the folder "jtqj" to the working directory "app".
Then we can run a mvn clean install, this will generate the .war with all the files needed.
Lastly, to be able to deploy it I used the adoptopenjdk. This way you can launch the generated war using the "-jar" command on the ENTRYPOINT, at first I used CMD, but my tutor explained to me that in this cases is better to use ENTRYPOINT. 
After that, I specified the file to launch and exposed it on the port 8081. _Important: you have to specify where the .war is situated after you copy it._
## DOCKER COMPOSE
***
## REVERSEPROXY
***
###Reverseproxy commit: 
-Removed the ports from the back and front services in the docker-compose.yml
-Fixed the proxy_pass https from backend so that it can properly launch

Jenkins