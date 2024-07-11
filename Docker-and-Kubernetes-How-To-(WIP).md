# How To Dockerize

Welcome to the Docker-and-K8s-Documentation wiki! This wiki is to provide a quick guide on how to Dockerize an application and how to deploy it to Kubernetes. This guide is going to focus on using Docker and Kubernetes with a Windows machine, in this case Windows 10. 

## Docker and Containers
Before we get started, let's talk about containers. They are essentially bite-size virtual machines, but they only have what's required for the purpose of the program. Docker is the tool that allows you to create, debug, and overall manage containers. This allows you to take an application, and deploy it in a way that is efficient and scalable. 

## Prerequisites

Before you can use Docker Desktop, the application that allows you to containerize your application, you need to do two things. 
1. You need to have Virtualization and have it enabled on your machine. For me, it was turned off so I went into Bios and turned that on. This is needed for WSL 2. Which brings me to...
2.  Install WSL 2: You can follow this link to a quick install [guide](https://learn.microsoft.com/en-us/windows/wsl/install).

Once these are done, you can go to the [Docker Site](https://docs.docker.com/desktop/install/windows-install/) to install Docker Desktop. You'll need to create an account but besides that, it should install with no problem. 

## The App's Dockerfile

Now that you have Docker Desktop installed and working, we can look to getting the application ready for Containerizing.  If you don't have an application, for practice you can use my Spring Starter app in the repo by running: `git clone https://github.com/imSkullKid/Docker-and-K8s-Documentation.git`. In the project, you'll see the Dockerfile, which holds the commands that will be needed to create an image of your application. 

## Dockerfile

So the Dockerfile operates with specific keywords that act as commands to run. Common keywords are: 
- **FROM**: This is where you will get your **base** image. You can find images at https://hub.docker.com/. To find the right image, look for your tech stack. Since the sample app uses Java, we can use [Insert image]
- **WORKDIR**: Creates a directory that will act as the main application directory.
- **COPY**: Copies desired files too the image.
- **ARG**: will define a variable that can be used in and outside the Dockerfile. Inside, it allows you to create a placeholder argument for a parameter. Outside, it allows you to insert said parameter when running the `docker build` command.
- **EXPOSE**: This actually doesn't publish the port, but tells the user what port to publish during container building with the `-p` flag. 
- The `EXPOSE` instruction informs Docker that the container listens on the specified network ports at runtime. You can specify whether the port listens on TCP or UDP, and the default is TCP if the protocol is not specified.
-  **CMD and ENTRYPOINT** : These two commands have a similar purpose, they go at the end of the Dockerfile and will run a command when the container spins up to activate your application. You only need one of CMD or ENTRYPOINT. Simply put, the  `ENTRYPOINT`  specifies a command that will always be executed when the container starts.
The  `CMD`  specifies arguments that will be fed to the  `ENTRYPOINT`. 
<br>
These are going to be the commands you use most frequently, but if you have a different need, you can go to the [Dockerfile Reference Docs](https://docs.docker.com/engine/reference/builder/) to get a list of all commands in the Dockerfile. The Dockerfile I have in my repo looks like this:
```
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
COPY pom.xml ./
ARG JAR_FILE
COPY ${JAR_FILE} app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```
So in this Dockerfile, we have 7 steps. 
1. Pull in a base image, the `eclipse-temurin:17-jdk-alpine`
2. Create a directory inside of the image called `/app`
3. Copy the pom.xml to the base directory
4. Create an argument called JAR_FILE which we can pass in during the build. (Alternatively, you can explicitly state the directory to get the jar with `dir/*.jar` with the asterisk being a wild card.
5. Copy the `JAR_FILE` and rename it to the `app.jar`.
6. Instructions for a user to expose the port for the container to listen to.
7. Execute the command inside the container to start the application. 

Now for the last step...

# Building the Image and Container

So first we build the image. Go to the directory with the Dockerfile and run - `docker build --build-arg JAR_FILE=target/*.jar -t newimage .`This is where we provide the value for ${JAR_FILE}. After the image is created, you use the Docker run command like so: `docker run -p 8080:8080 newimage` with 
 `-p` publishing the port. After the container is running, go to `localhost:8080` in your browser to view the application in action. 



## Additional Resources
https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
<br>
https://spring.io/guides/topicals/spring-boot-docker/