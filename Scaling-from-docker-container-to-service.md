

1. define docker-compose.yml, define the repo image/port/other configurations
2. docker swarm init
3. stack deploy -c docker-compose.yml spring-boot-docker
4. docker service ls:

192-168-1-4:docker-example hwchan$ docker service ls
ID                  NAME                     MODE                REPLICAS            IMAGE                            PORTS
jyqr5k88p5ox        spring-boot-docker_web   replicated          5/5                 kcbear/spring-boot-rest:latest   *:8080->8080/tcp

5. docker container ls
CONTAINER ID        IMAGE                            COMMAND                  CREATED             STATUS              PORTS               NAMES
da753324fc26        kcbear/spring-boot-rest:latest   "java -cp app:app/li…"   4 minutes ago       Up 4 minutes                            spring-boot-docker_web.1.w68mibmwafyrluf7sflb099vb

6. to debug, from the startup log, it is extremely slow to boot up the application:
192-168-1-4:docker-example hwchan$ docker logs da753324fc26

2019-03-17 10:51:20 INFO  poc.app.Application - Starting Application on da753324fc26 with PID 1 (/app started by root in /)...
2019-03-17 10:55:16 INFO  o.s.b.w.e.tomcat.TomcatWebServer - Tomcat initialized with port(s): 8080 (http)
2019-03-17 10:55:19 INFO  o.a.catalina.core.StandardService - Starting service [Tomcat]
2019-03-17 10:55:19 INFO  o.a.catalina.core.StandardEngine - Starting Servlet Engine: Apache Tomcat/8.5.34
2019-03-17 10:55:21 INFO  o.a.c.core.AprLifecycleListener - The APR based Apache Tomcat Native library which allows optimal performance in production environments was not found on the java.library.path: [/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64/server:/usr/lib/jvm/java-1.8-openjdk/jre/lib/amd64:/usr/lib/jvm/java-1.8-openjdk/jre/../lib/amd64:/usr/java/packages/lib/amd64:/usr/lib64:/lib64:/lib:/usr/lib]

6. to tear down: 
docker stack rm spring-boot-docker