This document is not showing every steps of docker commands, it expects the reader with basic knowledge docker commands and architecture(image/container/service)

Installation of docker is simple as official documentation:

https://docs.docker.com/docker-for-mac/install/

A spring-boot rest service project is used for this docker POC, check the README.txt to build the gradle project.
Basically, I am following the spring documentation, https://github.com/spring-guides/top-spring-boot-docker

This gradle plugin is handy to manage docker tasks, reference:  https://plugins.gradle.org/plugin/com.palantir.docker

Benefit of Palantir:
1. gradle task/scripts, easy to pick up
2. multiple layers of cachable application dependencies to speed up docker image build
3. it is no longer a fat jar and you will have to define clearly about the main class to bootstrap


To summarise, from building a docker image to publish:
1. make the DockerFile
2. use command, `docker build -t` 
3. tag your image, `docker tag` 
4. push tagged image to user repo, `docker push`
5. to run a docker container with a remote docker image, `docker run -p 8080:8080 kcbear/spring-boot-rest`


Cheat sheet:

   * docker build -t poc/spring-boot-rest .
   * docker run -p 8080:8080 poc/spring-boot-rest 
   * * http://localhost:8080/accounts/ will redirect to the webapp 8080, no surprise
   * docker run -p 8080:8081 poc/spring-boot-rest
   * * this won't work, as the 
   * docker run -p 7070:8080 poc/spring-boot-rest
   * * Interesting, http://localhost:7070/accounts/ will redirect to the webapp 8080

   * To share your docker image, first tag it:
   * * docker tag `image` `username`/`repository`:`tag`
   * * docker tag poc/spring-boot-rest kcbear/spring-boot-rest:latest
   * Then publish it:
   * * docker push `username`/`repository`:`tag`
   * * docker push kcbear/spring-boot-rest:latest
   * To run a remote image:
   * * docker run -p 8080:8080 kcbear/spring-boot-rest
   * To pull the remote docker image (if you decide not running directly from a remote repo)
   * * docker pull kcbear/spring-boot-rest

   * Docker housekeeping, reference: https://linuxize.com/post/how-to-remove-docker-images-containers-volumes-and-networks/
   * * docker system prune
   * * docker images/docker images rm `image id` -f

