# How To Dockerize

Welcome to the Docker-and-K8s-Documentation wiki! This wiki is to provide a quick guide on how to Dockerize an application and how to deploy it to Kubernetes. This guide is going to focus on using Docker and Kubernetes with a Windows machine, in this case Windows 10. 


## Prerequisites

Before you can use Docker Desktop, the application that allows you to containerize your application, you need to do two things. 
1. You need to have Virtualization and have it enabled on your machine. For me, it was turned off so I went into Bios and turned that on. This is needed for WSL 2. Which brings me to...
2.  Install WSL 2: You can follow this link to a quick install guide: https://learn.microsoft.com/en-us/windows/wsl/install

Once these are done, you can go to https://docs.docker.com/desktop/install/windows-install/ to install Docker Desktop. You'll need to create an account but besides that, it should install no problem. 

## The App's Dockerfile

Now that you have Docker Desktop installed and working, we can look to getting the application ready for Containerizing.  If you don't have an application, for practice you can use my Spring Starter app in the repo by running: git clone https://github.com/imSkullKid/Docker-and-K8s-Documentation.git. In the base of your repository create a blank text file named "Dockerfile". The "D" can be lowercase but typically it's capitalized. 

## Dockerfile

So the Dockerfile operates with specific keywords that act as commands to run. Common keywords are: 
- **FROM**: This is where you will get your **base** image. You can find images at https://hub.docker.com/. To find the right image, look for your tech stack. Since the sample app uses Java, we can use [Insert image]
- **WORKDIR**: Creates a directory that will act as the main application directory.
- **COPY**: Copies desired files too the image.
- **ARG**: will define a variable that can be used in and outside the Dockerfile. Inside, it allows you to create a placeholder argument for a parameter. Outside, it allows you to insert said parameter when running the `docker build` command.
-  **CMD and ENTRYPOINT** : These two commands have a similar purpose, they go at the end of the Dockerfile and will run a command when the container spins up to activate your application. You only need one of CMD or ENTRYPOINT. The  `ENTRYPOINT`  specifies a command that will always be executed when the container starts.
The  `CMD`  specifies arguments that will be fed to the  `ENTRYPOINT`. 
-  





## Additional Resources
https://docs.docker.com/develop/develop-images/dockerfile_best-practices/