Executing containers is the core feature of Docker. In this lesson we will dive into the process of executing containers using
docker run . We will demonstrate how to use this command, and learn some of the important options and flags that can be
used with it. We will also discuss some additional commands that can allow us to manage containers on a host. After
completing this lesson, we'll know how to run and manage containers with Docker.
Relevant Documentation
https://docs.docker.com/engine/reference/run/
Lesson Reference
Run a simple container using the hello-world image:
docker run hello-world
Run a container using a specific image tag:
docker run nginx:1.15.11
Run a container with a command and arguments:
docker run busybox echo hello world!
Run an Nginx container customized with a variety of flags:
List any currently running containers:
docker ps
List all containers, both running and stopped:
docker ps -a
Stop the Nginx container:
docker container stop nginx
Start a stopped container:
docker container start nginx
Delete a container (but it must be stopped first):
docker container rm nginx