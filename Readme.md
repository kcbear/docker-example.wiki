As simple as official documentation:

https://docs.docker.com/docker-for-mac/install/

A spring-boot rest service project is used for this docker POC, check the README.txt to build the gradle project.
Basically, I am following the spring documentation, https://github.com/spring-guides/top-spring-boot-docker

This gradle plugin is handy to manage docker tasks, reference:  https://plugins.gradle.org/plugin/com.palantir.docker

Benefit of Palantir:
1. gradle task/scripts, easy to pick up
2. multiple layers of cachable application dependencies to speed up docker image build
3. it is no longer a fat jar and you will have to define clearly about the main class to bootstrap

Cheat sheet:

   * docker build  -t myorg/myapp .
   * docker run -p 8080:8080 myorg/myapp 
   * * http://localhost:8080/accounts/ will redirect to the webapp 8080, no surprise
   * docker run -p 8080:8081 myorg/myapp 
   * * this won't work, as the 
   * docker run -p 7070:8080 myorg/myapp 
   * * Interesting, http://localhost:7070/accounts/ will redirect to the webapp 8080



