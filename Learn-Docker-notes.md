# Docker learning

### what is a container: 
pkg app with all dependencies and config. 
pkg can be easily moved around (portability). Makes deployment and development easier 

### where do they live? 
public/private repository. public repository = dockerhub portal

### What problem does container solve? 
team of developers working on an application. ex, you have a JS app and need postgres sql, redis for messaging. Every developer will need to install the binaries in their local dev env. Multiple steps of installation and it could go wrong. Setting up a new env can be tedious.
With containers, you do not have to install any of these pkgs on top of the OS. Container has its own isolated env. packaged with all needed configuration. 1 cmd to fetches the container and starts the container. Can run same app with 2 different versions in the local env w/o conflicts

### How containers help improve application deployment?
before: developer will give the .jar file + instructions, DB service + instructions passed on to operations team. Problem with this approach is, this is tedious and conflicts may arise, instructions missed out / misinterpretation of instructions after: pull the container from the container repository and deploy, no server configuration. only requirement is to have docker runtime installed on the server which is a 1 time effort

### what is a container?
made up of images. layers of stacked images and at the base there is usually a small linux based image (ex, alpine). Base image being small allows container size to be small. On top of base image there will be the application image.

docker run <image>
docker ps --> shows running containers

docker image: actual pkg. artifact which is movable. and its not running.
docker container: running instance of image. when we pull the image to a local m/c and is started. And its running

### docker vs VM
OS level: OS has 2 layers, kernel and application layer.
docker virtualizes the application layer. Uses kernel of the host
VM has the application layer + kernel. So, it does not use the host kernel

docker images are smaller vs VM's
docker is much faster than VM's

VM image of any OS can be run on any host. Docker will not allow that.

docker pull <image> --> pulls the image from repository to local
docker run <image> --> starts the container
docker run -d <image> - starts the container in the background
docker stop <image> --> stops the container
docker start <image> --> starts the container
docker run = docker pull + docker start
docker ps --> shows which containers are running
docker ps -a --> list out all containers (active or inactive)
docker rm <container id> --> remove container
docker run -p<PC port>:<container port> <image> --> run container mapped to specific ports on PC. This allows for running different versions of the application and have access to them
docker logs <container id / container name> --> shows the logs of that particular docker container
docker run <image> --name <container name> --> allows for naming containers
docker exec <container id / container name> -it /bin/bash --> allows to get in as root into the docker container
docker network ls --> lists the docker networks
docker logs <container id / container name> -f --> realtime logs
docker build -t <app name> <directory>

## Demo Project
development --> CI/CD --> deployment (in stage/prod)

### Overview:
developing a java script application, use mongo DB from docker hub --> commit the js to git --> use jenkins for CI, build js app and create docker image --> push this to docker repository --> dev server pulls the application from docker repository and mongo DB from docker hub and both run as a app. if a engineer logs into the dev server, they can test/use the app

![](![app-building](https://user-images.githubusercontent.com/45496681/118317676-fdaf5900-b515-11eb-9798-b4fe7b1b4418.png))

|----------------|   |----------------|            |---------|
|HTML 5 Frontend | + |node js backend |----------> |Mongo DB | docker container
|----------------|   |----------------|            |---------|
       app in docker container                          |
       localhost:3000/my-app                            |
                                                        |
                                                   |--------------|
                                                   | mongo express| docker container
                                                   |--------------|
                                                 localhost:8081/db/my-db


JS, nodejs app + mongo DB from docker hub

develop a UI app using javascript and html5 in the front, node js in the backend + integrate with mongo DB database. access: localhost:3000/my-app

also, use docker container of mongo UI ie. mongo express. access: localhost:8081/db/my-db

docker network create mongo-network
docker network ls

docker run -d \
-p 27017:27017 \
-e MONGO_INITDB_ROOT_USERNAME=admin \
-e MONGO_INITDB_ROOT_PASSWORD=passw0rd \
--name mongodb \
--net mongo-network \
mongo --> run the docker container for mongo

docker run -d \
-p 8081:8081 \
-e ME_CONFIG_MONGODB_ADMINUSERNAME=admin \
-e ME_CONFIG_MONGODB_ADMINPASSWORD=passw0rd \
--net mongo-network \
--name mongo-express \
-e ME_CONFIG_MONGODB_SERVER=mongodb \
mongo-express --> run mongo express container and can connect to mongo db

checkout mongo-express via http://localhost:8081

database called "my-db" created
collection (table) called "users" created

ensure npm is installed
goto app directory where all files including index.html & server.js are located
node server.js

checkout the page at localhost:3000

edit the data and observe the column in database, also observe the logs in the mongodb container

overview of index.html, written in html5
define sizes of various elements in the page --> use javascript functions to initialize, update profile requests, 
update profiles --> body of html contains name, email, interest and edit profile button --> class container

overview of server.js, written in javascript
definitions --> get inputs from index.html --> start app locally / start app as docker container -->
define DB to use --> catch exceptions

docker compose:
makes it easier to run multiple docker run commands
will also take care of creating a common network for the containers
docker run commands written in a structured way and 'docker compose' uses it to run and interact with
the containers

create a yaml file which has inputs to the docker compose (ex, mongo.yaml)

docker-compose -f <yaml file> up -d --> brings up the containers specified in the yaml file
docker-compose -f <yaml file> down --> brings down the containers specified in the yaml file, removes n/w

when container is restarted, data is lost. No data persistence in the container itself
--> docker volumes allow for data persistence

till above, application developed and tested, next step is deployment ie. pkg the js app in a container
and deploy

|----------|     commit
|docker hub| -------------> GIT --------> CI Jenkins -----------> push to docker repository
|----------|                              					
      |                                  builds js app &	
      |									creates docker image
|-------------|							based on Dockerfile in GIT repository
|mongodb      |
|mongo express|
|js           |
|-------------|
js app

docker file:
is a blueprint for building docker images and is called docker file

since this is a js app, we need a node application, instead of basing on alpine/base linux which requires
us to install node application

docker file syntax:
FROM node

ENV MONGO_DB_USERNAME=admin \
    MONGO_DB_PWD=passw0rd
    
RUN mkdir -p /home/app --> directory is created inside the container

COPY ./home/app --> executes on the host

CMD ["node", "server.js"] --> entry point command

Image layers for the app:

|------------------|
| app:1.0          | FROM node:13-alpine
|------------------|
|------------------|
| node:14-alpine   | FROM alpine:3.11
|------------------|
|------------------|
| alpine:3.11      |
|------------------|

create the Dockerfile

docker build -t my-app:1.0 . --> build the docker image. simulated what Jenkins does. Jenkins takes the docker file
and builds the docker images based on the docker file

whenever you adjust the Dockerfile, docker image needs to be rebuilt

docker run my-app:1.0 --> run the docker container
checkout the logs using docker logs <container id>
get into the container using docker exec -ot <container id>

Private docker registry: create private repository for docker images in AWS ECR, how to build and tag
images, push them into a private repository

step 1: create a private repository for docker (also called docker registry). Here, we will do it on AWS

use service ECR (elastic container registry) - meant for storing, managing, sharing and deploying container
images and artifacts anywhere.

AWS > ECR > create respository > "my-app" repository name with namespace already populated

step 2: push the docker container image to this repository

authenticate to ECR via login credentials --> aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin 394337339376.dkr.ecr.ap-south-1.amazonaws.com
--> should get "Login succeeded" message

tag the image --> docker tag my-app:1.0 394337339376.dkr.ecr.ap-south-1.amazonaws.com/my-app:1.0

push the image to ECR repository --> docker push 394337339376.dkr.ecr.ap-south-1.amazonaws.com/my-app:1.0
--> check in the ECR repository and the image should be available

step 3: create and push a version 1.1 of the app

make modification to the Dockerfile or server.js --> docker build -t my-app:1.1
--> docker tag my-app:1.1 394337339376.dkr.ecr.ap-south-1.amazonaws.com/my-app:1.1
--> docker push 394337339376.dkr.ecr.ap-south-1.amazonaws.com/my-app:1.1
check in the ECR repository and version 1.1 should be available

deploy containerised app: after building the the containerized app and saving it to a private repository, 
deploy it on a development/integration server. Use docker-compose to deploy that application.

step 1: on the dev/integration server, deploy:
(a) deploy the application from the private repository
(b) deploy mongo DB, mongo express from docker hub

modify server.js to connect to mongodb and not localhost
build the image
export the image to AWS ECR
modify mongo.yaml file to contain my-app
services:
    my-app:
        image: 394337339376.dkr.ecr.ap-south-1.amazonaws.com/my-app:1.0
        ports:
            - 3000:3000 
            
docker compose -f mongo.yaml up --> will bring up my-app, mongodb and mongo-express in a conainter
--> access localhost:8081 and localhost:3000 to see the app working

This completes the workflow where a dev/integration server is pulling the image from private repository
and other images from dockerhub, whole application was deployed and started using docker compose and
docker run.

Docker volumes: used for data persistence. if you have DB/stateful application, that is where its needed
Problem: when container is removed/restarted data is gone
solution: Docker volumes attaches a physical file system from host to the virtual file system on the container
when container writes to its file system, this gets replicated to the physical file system on the host
and vice versa

Type: host volumes
you decide where on the host file system the reference is made
docker run -v <host directory>:<container directory>

Type: anonymous volumes
for each container a physical folder is automatically generated by docker that gets mounted 
docker run -v <container directory>

Type: named volumes
an improvement to anonymous volumes. allows you to reference the volume on the host by a name vs
being anonymous.
should be used in production
docker run <name>:<container directory>

In yaml file:
define the volume under the service

services:
    mongodb:
    
         volumes:
             - db-data:/var/lib/mysql/data

volumes:
    db-data
    
modify yaml file to include:

volumes:
    mongo-data:
        driver: local
        
and reference in mongodb
volumes:
            - mongo-data:/data/db

start the container using docker compose --> make modifications --> save the data --> restart the container
--> you should see the saved data persist (was not the case earlier before docker volumes)

screen ~/Library/Containers/com.docker.docker/Data/com.docker.driver.amd64-linux/tty --> does not work for me

another way:
docker run -it --privileged --pid=host debian nsenter -t 1 -m -u -n -i sh
ls /var/lib/docker/volumes/my-app_mongo-data/_data --> is the local storage volume
in the docker container /data/db should have similar data to the above

One of the next challenges is: manually managing hundreds of containers
--> to solve that, there are container orchestration tools ex, Kubernetes which help in automating the
management of containers
