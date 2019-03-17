

1. define docker-compose.yml, define the repo image/port/other configurations
2. docker swarm init
3. stack deploy -c docker-compose.yml spring-boot-docker
4. **docker service ls**

ID                  NAME                     MODE                REPLICAS            IMAGE                            PORTS
jyqr5k88p5ox        spring-boot-docker_web   replicated          5/5                 kcbear/spring-boot-rest:latest   *:8080->8080/tcp

5. **docker container ls**

CONTAINER ID        IMAGE                            COMMAND                  CREATED             STATUS              PORTS               NAMES
da753324fc26        kcbear/spring-boot-rest:latest   "java -cp app:app/li…"   4 minutes ago       Up 4 minutes                            spring-boot-docker_web.1.w68mibmwafyrluf7sflb099vb

6. to debug, from the startup log, it is extremely slow to boot up the application (0.5 CPU/500M):
curl -4 http://localhost:8080/accounts/

**docker logs da753324fc26**
* docker logs 615877968aac | grep -i 'listing accounts'
* * 2019-03-17 11:03:48 INFO  p.a.web.controller.AccountController - Received listing accounts request
* * 2019-03-17 11:04:08 INFO  p.a.web.controller.AccountController - Received listing accounts request
* * 2019-03-17 11:05:05 INFO  p.a.web.controller.AccountController - Received listing accounts request

* docker logs e388fb1335d7 | grep -i 'listing accounts'
* * 2019-03-17 11:05:11 INFO  p.a.web.controller.AccountController - Received listing accounts request

6. to tear down: 
**docker stack rm spring-boot-docker**