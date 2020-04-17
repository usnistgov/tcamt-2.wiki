## Your First Docker

#### Installing Docker on OS

**Docker** supports installation packages on Mac, Linux and Windows. To install the community version of Docker, see the following link:

- [Install Docker for Mac](https://docs.docker.com/docker-for-mac/install/)
- [Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
- [Install Docker for Windows](https://docs.docker.com/docker-for-windows/install/)

#### Running TCAMT

Download **Dockerfile** and **docker-compose.yml** using github.

```
$ git clone https://github.com/usnistgov/tcamt-2
$ cd tcamt-2
$ git checkout sso
$ cd docker
```

The easiest way to start **TCAMT** is as below. It will take some time to install and configure hl7-auth, frontend, and backend.
```
$ docker-compose run -p 8080:8080 tcamt
...
...
2020-04-17 14:23:20.165  INFO 86 --- [  restartedMain] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2020-04-17 14:23:20.167  INFO 86 --- [  restartedMain] g.n.h.hl7.tcamt.webapp.TcamtApplication  : Started TcamtApplication in 2.174 seconds (JVM running for 2.427)
```

Check if the docker container is running
```
$ docker ps -a
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS                     PORTS                                         NAMES
d910f34eda52        acetcom/hl7-tcamt    "docker-entrypoint.s…"   4 minutes ago       Up 4 minutes               8090/tcp, 0.0.0.0:8080->8080/tcp, 27017/tcp   docker_tcamt_run_4b4f332f5746
2b0b8964755a        acetcom/hl7-auth     "docker-entrypoint.s…"   5 minutes ago       Up 5 minutes               0.0.0.0:8090->8090/tcp, 27017/tcp             docker_auth_1
068dc1ea5509        acetcom/hl7-common   "docker-entrypoint.s…"   5 minutes ago       Exited (0) 5 minutes ago                                                 docker_common_1
b60f6573da26        mongo                "docker-entrypoint.s…"   5 minutes ago       Up 5 minutes               0.0.0.0:27017->27017/tcp                      hl7-mongodb
```

#### Getting MongoDB with importing data
And then, import a default data using MongoDB Client program.
```
$ mongodump --out=/tmp/dump/

$ mongorestore --db igamt-user /tmp/dump/igamt-user
$ mongorestore --db igamt /tmp/dump/igamt
$ mongorestore --db igamt-hl7 /tmp/dump/igamt-hl7
$ mongorestore --db tcl /tmp/dump/tcl
```

Verify that the data has been moved correctly.
```
$ mongo
> use igamt-user
> db.account.count();
1
```

#### Using TCAMT

- Go to **http://localhost:8080/** using your web browser. 
- Login with Username **robnist** and Password **Q1w2e3r4**.

#### Removing all container.

**Ctrl^C** stops the current container. 
```
^C
2020-04-17 14:27:59.246  INFO 86 --- [extShutdownHook] o.s.s.concurrent.ThreadPoolTaskExecutor  : Shutting down ExecutorService 'applicationTaskExecutor'
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  04:43 min
[INFO] Finished at: 2020-04-17T14:27:59Z
[INFO] ------------------------------------------------------------------------
```

See the container status.
```
$ docker ps -a
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS                      PORTS                               NAMES
d910f34eda52        acetcom/hl7-tcamt    "docker-entrypoint.s…"   5 minutes ago       Exited (0) 28 seconds ago                                       docker_tcamt_run_4b4f332f5746
2b0b8964755a        acetcom/hl7-auth     "docker-entrypoint.s…"   6 minutes ago       Up 6 minutes                0.0.0.0:8090->8090/tcp, 27017/tcp   docker_auth_1
068dc1ea5509        acetcom/hl7-common   "docker-entrypoint.s…"   6 minutes ago       Exited (0) 6 minutes ago                                        docker_common_1
b60f6573da26        mongo                "docker-entrypoint.s…"   6 minutes ago       Up 6 minutes                0.0.0.0:27017->27017/tcp            hl7-mongodb
```

Remove the **tcamt** container that has already **exited**.
```
$ docker rm $(docker ps -qa --no-trunc --filter "status=exited")
d910f34eda52e77fcf87c7d55fcdac6ef42865cde2c859a8751efe6c2f082089
068dc1ea550939c166d739ebb10c8f1638627ff11d9a563014f3aded205573ca
```

See the container status again.
```
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                               NAMES
2b0b8964755a        acetcom/hl7-auth    "docker-entrypoint.s…"   7 minutes ago       Up 7 minutes        0.0.0.0:8090->8090/tcp, 27017/tcp   docker_auth_1
b60f6573da26        mongo               "docker-entrypoint.s…"   7 minutes ago       Up 7 minutes        0.0.0.0:27017->27017/tcp            hl7-mongodb
```

Stop **mongodb**/**auth** containers.
```
$ docker-compose stop
Stopping docker_auth_1 ... done
Stopping hl7-mongodb   ... done
```

Check docker container status.
```
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                       PORTS               NAMES
de7d47c67bcb        acetcom/hl7-auth    "docker-entrypoint.s…"   21 seconds ago      Exited (143) 2 seconds ago                       docker_auth_1
d242d678e55b        mongo               "docker-entrypoint.s…"   22 seconds ago      Exited (0) 2 seconds ago  
```

Remove all containers. 
```
$ docker-compose down
Removing docker_auth_1 ... done
Removing hl7-mongodb   ... done
Removing network docker_default
```

Now, all containers were stopped and removed.
```
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS                       PORTS               NAMES
```

## Docker Developement Environment

#### In the host machine

Run **dev** container.
```
$ docker-compose run -p 8080:8080 dev
Successfully built c5b42632f330
Successfully tagged acetcom/hl7-dev:latest
WARNING: Image for service dev was built because it did not already exist. To rebuild this image you must use `docker-compose build` or `docker-compose up --build`.
Welcome to the Docker Development
acetcom@e82197aa9ed4:~$ 
```

#### In the docker container

Git clone.

```
acetcom@e82197aa9ed4:~$ mkdir git
acetcom@e82197aa9ed4:~$ cd git
acetcom@e82197aa9ed4:~$ cd git
acetcom@e82197aa9ed4:~/git$ git clone https://github.com/usnistgov/hl7-auth
acetcom@e82197aa9ed4:~/git$ git clone https://github.com/usnistgov/tcamt-2
```

Install **hl7-auth** module to the maven repository.
```
acetcom@e82197aa9ed4:~/git$ cd hl7-auth
acetcom@e82197aa9ed4:~/git/hl7-auth$ mvn install
```

Build **tcamt-2** frontend.
```
acetcom@e82197aa9ed4:~/git/hl7-auth$ cd ../tcamt-2/
acetcom@e82197aa9ed4:~/git/tcamt-2$ git checkout sso
acetcom@e82197aa9ed4:~/git/tcamt-2$ cd frontend/
acetcom@e82197aa9ed4:~/git/tcamt-2/frontend$ bower install
acetcom@e82197aa9ed4:~/git/tcamt-2/frontend$ npm install
acetcom@e82197aa9ed4:~/git/tcamt-2/frontend$ grunt build
```

Install **tcamt-2** module to the maven repository.
```
acetcom@e82197aa9ed4:~/git/tcamt-2/frontend$ cd ..
acetcom@e82197aa9ed4:~/git/tcamt-2$ mvn install -Dspring.data.mongodb.host=mongodb
```

Run TCAMT
```
acetcom@e82197aa9ed4:~/git/tcamt-2$ cd webapp
acetcom@e82197aa9ed4:~/git/tcamt-2/webapp$ mvn spring-boot:run -Dspring-boot.run.arguments="--spring.data.mongodb.host=mongodb --auth.url=http://auth:8090"
```

Finish **dev** container
```
^C2020-04-17 14:40:22.940  INFO 783 --- [extShutdownHook] o.s.s.concurrent.ThreadPoolTaskExecutor  : Shutting down ExecutorService 'applicationTaskExecutor'
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  56.342 s
[INFO] Finished at: 2020-04-17T14:40:23Z
[INFO] ------------------------------------------------------------------------

acetcom@e82197aa9ed4:~/git/tcamt-2/webapp$ exit
```

See the container status.
```
$ docker ps -a
CONTAINER ID        IMAGE                COMMAND                  CREATED             STATUS                     PORTS                               NAMES
e82197aa9ed4        acetcom/hl7-dev      "/bin/bash -c '/bin/…"   8 minutes ago       Exited (0) 3 seconds ago                                       docker_dev_run_d1938dd9e8ca
c8530e2b5463        acetcom/hl7-auth     "docker-entrypoint.s…"   9 minutes ago       Up 9 minutes               0.0.0.0:8090->8090/tcp, 27017/tcp   docker_auth_1
f6749157a80c        acetcom/hl7-common   "docker-entrypoint.s…"   9 minutes ago       Exited (0) 9 minutes ago                                       docker_common_1
d80f581b5cdc        mongo                "docker-entrypoint.s…"   9 minutes ago       Up 9 minutes               0.0.0.0:27017->27017/tcp            hl7-mongodb
```

## Removing docker volumes and images

Before removing volumes and images, you should stop all the container.
```
$ docker-compose down
Stopping docker_auth_1 ... done
Stopping hl7-mongodb   ... done
Removing docker_auth_1 ... done
Removing hl7-mongodb   ... done
Removing network docker_default
$ docker ps -a
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
```

Check all volumes.
```
$ docker volume ls
DRIVER              VOLUME NAME
local               0f0119af40caa5db9b238dea3c03c08a18d040e3a58c1dfd29ce9e0983d4c85d
local               2db00b465de2957914ae67fc98c7cd12e9ff26a99ee8d78309665d6b7ac53d77
local               3bfc64976c074389cbb150e1fabc62e9d26e9c875f6a2b5c1fb924c6b2d32f18
local               21dcfcdfb80efc931678330b3ac4da3af6d878ea8422a28276e5f8ec9675c8ec
local               30da903fa590156be6d35823222176e726da5b021e5a89888eb7c6fd3be5c24e
local               83a81b7a9bdffb5b8759ce4c05cfe9776083e427dba92acf864e9fc0afef55a1
local               952dbbbd943954e17aadb7c13efdaeff5a0c5e1fa9057a0c647e6058647a9c9f
local               a80b5dd7a00472680aa256d9b807d3c2c77ad59391df63d9d1fd6535d052c5a6
local               b2d25d28834b89bb533c548c095f0e28761edf6a296de5fad8609b3b1a4ce45a
local               bbf0789b4b0b3d0674fc6ea0240c16af9a6ab57d3d2b6e4b572f991fe036e681
local               d978b537ac3f481a51b5856a10f6159c6872473f6e4bc2a83df3da188f789ab3
local               docker_home
local               docker_mongodb
local               f2d5b0ef3cad1bb82eea7ca401657a1483a5961f4bac3db3238aaca3e4633192
local               f23b72208b2e55629b1911dccc5a38fdca1662aeee22dd68e5602c6c07fb66ac
local               f54c67c741b034bf041fd4f125746141664ed3ec59661e50773d3566bb6bd168
```

Remove all volumes. **Note that all imported mongodb data is also removed**.
```
$ docker volume rm $(docker volume ls -qf dangling=true)
```

Check all images.
```
$ docker images
REPOSITORY           TAG                 IMAGE ID            CREATED             SIZE
acetcom/hl7-dev      latest              c5b42632f330        9 minutes ago       1.2GB
acetcom/hl7-tcamt    latest              448fbbe9b8c2        18 minutes ago      1.97GB
acetcom/hl7-auth     latest              211d6bc35d28        20 minutes ago      1.08GB
acetcom/hl7-common   latest              157eb7d84eb7        20 minutes ago      908MB
mongo                latest              c5e5843d9f5f        3 weeks ago         387MB
```

Remove All images.
```
$ docker rmi $(docker images -q)
```
