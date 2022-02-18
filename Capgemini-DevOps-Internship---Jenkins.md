# CREATING A JENKINS PIPELINE
## Installing Jenkins
For the Jenkins installation the best idea was to create a docker-compose, even though for the moment Jenkins was the only container, in the future more would be needed. The installation was quite simple, as you can pull directly the image of Jenkins, but, on the docker-compose I stablished a volume, called jenkins_home, to be able to store the information needed from every use, that copied the information from the folder jenkins_home inside of the container.
### Creating the pipeline
-webhook
-crear la simple