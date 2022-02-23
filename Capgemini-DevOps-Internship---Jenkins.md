# CREATING A JENKINS PIPELINE
## Installing Jenkins
For the Jenkins installation the best idea was to create a docker-compose, even though for the moment Jenkins was the only container, in the future more would be needed. The installation was quite simple, as you can pull directly the image of Jenkins, but, on the docker-compose I stablished a volume, called jenkins_home, to be able to store the information needed from every use, that copied the information from the folder jenkins_home inside of the container.
### Access Jenkins Password
To be able to access the password for the first time installation you have to look for the password inside the container using the command: docker exec -it bin/bash
## Creating the first pipeline
I'll divide the Pipeline information in diverse parts to make it a lighter text.
### 1: Webhook
One of the most important things in a pipeline is to be able to guarantee the CICD, so its important that the pipeline triggers every time someone tries to push to the repository, in this case, mine.
To be able to do this I used the application ngrok. Its principal use is to create secure introspectable tunnels to localhost, this way I was able to use the GitHub webhooks sending the signal to my Jenkins, located in localhost:8080, which wouldn't be possible otherwise, through the tunnel created.
### 2: Jenkinsfile 
I used a Jenkinsfile to be able to create a declarative pipeline for my project. In the first version of this I analyzed 
