# CREATING A JENKINS PIPELINE
## Installing Jenkins
For the Jenkins installation the best idea was to create a [docker-compose.yml](https://github.com/JuanSRomero/jenkins-data/blob/main/docker-compose.yml), even though for the moment Jenkins was the only container, in the future more would be needed. The installation was quite simple, as you can pull directly the image of Jenkins, but, on the docker-compose I stablished a volume, called jenkins_home, to be able to store the information needed from every use, that copied the information from the folder jenkins_home inside of the container. For the creation of this pipeline were used various plugins that won't be listed.

## Installing SonarQube
For the creation of the SonarQube that was specified inside of the docker-compose.yml was also needed to run a command to be able to launch it.
```
sudo sysctl -w vm.max_map-count=262144
``` 
In my case I installed Windows terminal and also ubuntu to be able to launch linux commands in my windows computer. This command was needed because otherwise the container would not be able to launch.

### Access Jenkins Password
To be able to access the password for the first time installation you have to look for the password inside the container using the command: docker exec -it bin/bash

## Creating the pipeline
I'll divide the Pipeline information in diverse parts to make it an easier read.

### 1: Webhook
One of the most important things in a pipeline is to be able to guarantee the CICD, so its important that the pipeline triggers every time someone tries to push to the repository, in this case, mine.
To be able to do this I used the application [ngrok](https://ngrok.com/). Its principal use is to create secure introspectable tunnels to localhost, this way I was able to use the GitHub webhooks sending the signal to my Jenkins, located in localhost:8080, which wouldn't be possible otherwise, through the tunnel created.

### 2: Jenkinsfile 
I used a Jenkinsfile to be able to create a declarative pipeline for my project. In the first version of this I analyzed less content, but I'll show the last version
```
environment {
        //Paths
        ang_dir = 'angular'
        jtqj_dir = 'java/jtqj'
        java_dir = 'java'
        src_dir = 'src'

        //Tools of jenkins
        sonarEnv = 'sonarqube' 
        sonarTool = 'sonarqube'
        dockerTool = 'docker'

        //Credentials inside of jenkins
        nexus_username =  credentials('nexus_username')
        nexus_repository = credentials('nexus_repository') 
        nexus_password = credentials('nexus_password')
        nexus_ip = credentials('nexus_ip')
    }
```
In the enviroment I specified all the variables needed to the execution of the pipeline.
```
tools {
        maven 'mvn'
        nodejs 'NodeJs'
    } 
```
Tools from jenkins used in the pipeline.

After the declaration of tools and variables come the different stages in the jenkinsfile, where the code wil abe analized in parts.
```
stage('Install dependencies') {
            steps {
                dir(ang_dir){
                    //sh 'yarn --network-timeout 100000'
                    //sh 'yarn install'
                    sh 'npm install'
                }
            }
        }
```
First I had to declare the dir() where the commands would be launched. *This step will be used during every stage.
For this part I used the yarn command in first instance (need to install it in jenkins tools), because thats how it worked in the Dockerfile, but to use yarn was also needed to stablish a network timeout of 100000 to make sure it wouldn't stop because of it. But after some tries the npm install also worked in jenkins and ended up using it because it was faster.

```
stage('Build frontend') {
            steps {
                dir(ang_dir){
                    sh 'npm run build'
                }
            }
        }
```
This one was quite simple, as it was just a variation of the Dockerfile I created.

```
stage('SonarQube Analysis Front') {
            steps {
                script {
                    dir(ang_dir) {
                        def scannerHome = tool sonarTool
                        def props = readJSON file: 'package.json'
                        withSonarQubeEnv(sonarEnv) {
                            sh """
                                ${scannerHome}/bin/sonar-scanner -X \
                                    -Dsonar.projectKey=${props.name} \
                                    -Dsonar.projectName=${props.name} \
                                    -Dsonar.projectVersion=${props.version} \
                                    -Dsonar.sources=${src_dir}
                            """
                        }
                    }
                }
            }
        }
```
This was my first ever contact with SonarQube so had to learn exactly what it was and how to use it.
Had to define the variable 'scannerHome', that was basically the sonarTool created in beforehand, also had to declare 'props' this was basically to be able to access the information inside the package.json.
After that, I specified the use of the sonarqube tool from jenkins, and used the commands to launch sonar-scanner (-X to be able to see the debug version, which I needed to be able to see the first tries). The properties of the sonar project would be given through the 'props' created before, and the sources would be given using another of the enviroment variables. *Important= the dir variables work as a 'cd' so its needed to be careful with the path when you already are inside of another dir.

```
stage('Build backend') {
            steps {
                dir(jtqj_dir){
                    sh 'mvn clean install -Dmaven.test.skip=true'
                    }
                }
            
        }
```
For the backend no dependencies were needed that weren't already on Jenkins preinstalled. So building the backend was as easy as running a mvn clean install with a flag that skips compiling the tests and does not run them, beacuse this will be done in the next stop.

```
stage('Test backend') {
            steps {
                dir(jtqj_dir){
                    sh 'mvn clean test'
                }
            }
        }  
```
In this stage the tests for the previous step will be done.

```
//This step won't be used, instead Sonarqube analysis Back New will be used
stage('SonarQube Analysis Back') {
            steps{
                script{
                    dir(jtqj_dir){
                        withSonarQubeEnv(sonarEnv) {
                            sh "mvn sonar:sonar -e -X -Dsonar.projectKey=jtq_java \
                                    -Dsonar.projectName=jtq_java \
                                    -Dsonar.sources=${main_dir} \
                                    -Dsonar.tests=${test_dir} \
                                    -Dsonar.dependencyCheck.reportPath=../../dependency-check-report.xml"
                        }
                    }
                }
            }
        }
```
For this test I used a variation of the previous SonarQube used for Angular, using the same tool from jenkins, but there was a mistake, when you try to declare the sources and the tests it will try to run the tests twice and it will give an error stopping the exectution. So the solution was to just run the test inside the java/jtqj

```
stage('SonarQube Analysis Back New') {
            steps{
                script{
                    dir(jtqj_dir){
                        withSonarQubeEnv(sonarEnv) {
                            sh "mvn sonar:sonar -Dsonar.dependencyCheck.reportPath=../../dependency-check-report.xml"
                        }
                    }
                }
            }
        }
```
Using this I was able to run the sonarqube without problems.

Finally we arrived to the last step, creating the Docker Images of both the frontend and backend. For this was also needed to install Docker inside the jenkins container using a tool inside jenkins, but it was giving problems.

```
stage('Initialize docker'){
            steps{
                script {
                    def dockerHome = tool dockerTool
                    //env.PATH = "${dockerHome}/bin:${env.PATH}"
                }
            }
        }
```
To be able to use the tool was needed to initialize it, but as I said it was giving problems, so changed the approach and instead I installed docker inside the jenkins container in beforehand. As can be seen in the [jenkins Dockerfile](https://github.com/JuanSRomero/jenkins-data/blob/main/Dockerfile).

```
stage('Building image backend') {
            steps{
                script {
                    dir(java_dir){
                        sh 'docker build -t "backend" .'
                    }
                }
            }
        }
```
```
stage('Building image frontend') {
            steps{
                script {
                    dir(ang_dir){
                        sh 'docker build -t "frontend" .'
                    }
                }
            }
        }
```
Once the docker is installed its easy to build the image, just use the commands as if it were a powershell for example, for both backend and frontend.

Finally to upload it to our nexus created in the [docker-compose.yml](https://github.com/JuanSRomero/jenkins-data/blob/main/docker-compose.yml).
```
stage('Uploading backend to Nexus') {
            steps{  
                script {
                    sh " docker login -u $nexus_username -p $nexus_password 127.0.0.1:8082 "
                    sh " docker tag backend 127.0.0.1:8082/repository/repo:backend"
                    sh " docker push 127.0.0.1:8082/repository/repo:backend"
                    }
                }
            }
```
```
stage('Uploading frontend to Nexus') {
            steps{  
                script {
                    sh " docker login -u $nexus_username -p $nexus_password 127.0.0.1:8082 "
                    sh " docker tag frontend 127.0.0.1:8082/repository/repo:frontend"
                    sh " docker push 127.0.0.1:8082/repository/repo:frontend"
                    }
                }
            } 
```
To be able to upload it to the nexus first is needed to login inside the nexus, to do this I used the jenkins credentials, after this is done is needed to tag the image with the link to the repository specifiying wich version is used and then pushing it. *This can also be done to dockerHub instead of nexus changing the link of the repository.