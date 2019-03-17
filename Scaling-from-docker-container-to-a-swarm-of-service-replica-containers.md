

1. define docker-compose.yml, define the repo image/port/other configurations
2. docker swarm init
3. stack deploy -c docker-compose.yml spring-boot-docker
4. **docker service ls**

6461wpngnx72        spring-boot-docker_web   replicated          2/2                 kcbear/spring-boot-rest:latest   *:8080->8080/tcp

5. **docker container ls -q**

615877968aac

e388fb1335d7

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
**docker stack rm spring-boot-docker**/**docker swarm leave -f**