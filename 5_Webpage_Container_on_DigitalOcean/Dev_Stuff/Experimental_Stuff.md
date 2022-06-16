[Deploying a Web App with Docker & Github Actions | Part 1](https://www.youtube.com/watch?v=JsOoUrII3EY)

[Deploying a Web App to Digital Ocean with Docker & Nginx | Part 2](https://www.youtube.com/watch?v=hf8wUUrGCgU)

[Setting up a Digital Ocean Droplet With Docker](https://www.youtube.com/watch?v=dGBjBECs6m0)

[The Same Material But In Website Tutorial Form](https://didcoding.com/tutorial/setting-up-a-droplet-and-installing-docker/)

The Steps:
* setup a droplet and add ssh to it during creation
* ssh into it
* setup Docker on the droplet
* create a DOCR for yourself
* setup doctl on your droplet = Digital Ocean Command Line Interface


[Container Registry Quickstart](https://docs.digitalocean.com/products/container-registry/quickstart/)

Find another tutorial on how to launch a docker container from a Digital Ocean Droplet

## Command Line Stuff 1 - Docker Hub Stuff

thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker build -t my_static_website .
[sudo] password for thom:          
Sending build context to Docker daemon    554kB
Step 1/5 : FROM nginx
latest: Pulling from library/nginx
42c077c10790: Pull complete 
62c70f376f6a: Pull complete 
915cc9bd79c2: Pull complete 
75a963e94de0: Pull complete 
7b1fab684d70: Pull complete 
db24d06d5af4: Pull complete 
Digest: sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514
Status: Downloaded newer image for nginx:latest
 ---> 0e901e68141f
Step 2/5 : ENV FRIEND="Thom"
 ---> Running in 192a73778f77
Removing intermediate container 192a73778f77
 ---> b64a942c3c25
Step 3/5 : WORKDIR /usr/share/nginx/html
 ---> Running in e80f5d27116f
Removing intermediate container e80f5d27116f
 ---> c0f0423902bc
Step 4/5 : COPY Hello_Docker.html /usr/share/nginx/html
 ---> cae2d1ea8864
Step 5/5 : CMD cd /usr/share/nginx/html && sed -e s/Friend/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
 ---> Running in a2b380d2ddbf
Removing intermediate container a2b380d2ddbf
 ---> c46ed5ea4700
Successfully built c46ed5ea4700
Successfully tagged my_static_website:latest

Use 'docker scan' to run Snyk tests against images to find vulnerabilities and learn how to fix them
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ docker ps
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/containers/json": dial unix /var/run/docker.sock: connect: permission denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY          TAG       IMAGE ID       CREATED              SIZE
my_static_website   latest    c46ed5ea4700   About a minute ago   142MB
nginx               latest    0e901e68141f   2 weeks ago          142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker image push my_static_website
Using default tag: latest
The push refers to repository [docker.io/library/my_static_website]
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Preparing 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
denied: requested access to the resource is denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker login -u thomives
Password: 
WARNING! Your password will be stored unencrypted in /root/.docker/config.json.
Configure a credential helper to remove this warning. See
https://docs.docker.com/engine/reference/commandline/login/#credentials-store

Login Succeeded
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker image push my_static_website
Using default tag: latest
The push refers to repository [docker.io/library/my_static_website]
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Preparing 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
denied: requested access to the resource is denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push my_static_website
Using default tag: latest
The push refers to repository [docker.io/library/my_static_website]
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Preparing 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
denied: requested access to the resource is denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY          TAG       IMAGE ID       CREATED          SIZE
my_static_website   latest    c46ed5ea4700   12 minutes ago   142MB
nginx               latest    0e901e68141f   2 weeks ago      142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push thomives/my_static_website
Using default tag: latest
The push refers to repository [docker.io/thomives/my_static_website]
An image does not exist locally with the tag: thomives/my_static_website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker commit c46ed5ea4700 thomives/my_static_website
Error response from daemon: No such container: c46ed5ea4700
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY          TAG       IMAGE ID       CREATED          SIZE
my_static_website   latest    c46ed5ea4700   19 minutes ago   142MB
nginx               latest    0e901e68141f   2 weeks ago      142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ docker commit c46ed5ea4700 thomives/my_static_website
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Post "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/commit?author=&comment=&container=c46ed5ea4700&repo=thomives%2Fmy_static_website&tag=latest": dial unix /var/run/docker.sock: connect: permission denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker commit c46ed5ea4700 thomives/my_static_website
Error response from daemon: No such container: c46ed5ea4700
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker commit c46 thomives/my_static_website
Error response from daemon: No such container: c46
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY          TAG       IMAGE ID       CREATED          SIZE
my_static_website   latest    c46ed5ea4700   22 minutes ago   142MB
nginx               latest    0e901e68141f   2 weeks ago      142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker commit c46ed5ea4700 thomives/my-static-website
Error response from daemon: No such container: c46ed5ea4700
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker run -d -P my_static_website
9a0e5f407ca7faa19fa524c817e6b22672d51b139452ac59689b7b0eb8b4c683
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                     NAMES
9a0e5f407ca7   my_static_website   "/docker-entrypoint.…"   29 seconds ago   Up 28 seconds   0.0.0.0:49153->80/tcp, :::49153->80/tcp   practical_pasteur
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker commit 9a0e5f407ca7 thomives/my-static-website
sha256:698ed099a0c764c8cf72d2e4099b14c5b23ace45b567ab0dfcb87d2039fb2312
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push thomives/my-static-website
Using default tag: latest
The push refers to repository [docker.io/thomives/my-static-website]
bd338ad13589: Pushed 
cfa816e8fb2f: Pushed 
33e3df466e11: Pushed 
747b7a567071: Pushed 
57d3fc88cb3f: Pushed 
53ae81198b64: Pushed 
58354abe5f0e: Pushed 
ad6562704f37: Pushed 
latest: digest: sha256:19064ad5429e1eb86e2d7ef3e5edc7c0470b8f8c48cbe00f3a9ce7452f6f16f3 size: 1984
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
[sudo] password for thom:          
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/thomives/my-static-website]
bd338ad13589: Preparing 
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Waiting 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
unauthorized: authentication required
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl registry login

Command 'doctl' not found, but can be installed with:

sudo snap install doctl

thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                     NAMES
9a0e5f407ca7   my_static_website   "/docker-entrypoint.…"   24 minutes ago   Up 24 minutes   0.0.0.0:49153->80/tcp, :::49153->80/tcp   practical_pasteur
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps -a
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                     NAMES
9a0e5f407ca7   my_static_website   "/docker-entrypoint.…"   25 minutes ago   Up 25 minutes   0.0.0.0:49153->80/tcp, :::49153->80/tcp   practical_pasteur
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo snap install doctl
doctl v1.76.2 from DigitalOcean✓ installed
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/thomives/my-static-website]
bd338ad13589: Preparing 
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Waiting 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
unauthorized: authentication required
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo doctl registry login
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo doctl auth init
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/thomives/my-static-website]
bd338ad13589: Preparing 
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Waiting 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
unauthorized: authentication required
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo doctl registry login
Logging Docker in to registry.digitalocean.com
WARNING: Error loading config file: /root/.docker/config.json: open /root/.docker/config.json: permission denied
Warning: Using the doctl Snap? Grant access to the doctl:dot-docker plug to use this command with: sudo snap connect doctl:dot-docker
Error: open /root/.docker/config.json029372915: permission denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo snap connect doctl:ssh-keys :ssh-keys
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo snap connect doctl:dot-docker
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl auth list
default (current)
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl auth init --context api-starter-token
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl auth list
api-starter-token
default (current)
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl account get
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl auth init
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl account get
Email                  Droplet Limit    Email Verified    UUID                                    Status
thom.ives@gmail.com    10               true              19ead020-5ddf-4e58-8edd-704cd1b67783    active
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl compute droplet create --region tor1 --image ubuntu-18-
Error: (droplet.create) command is missing required arguments
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl compute droplet create --region tor1 --image ubuntu-18-04-x64 --size s-1vcpu-1gb dummy-droplet
ID           Name             Public IPv4    Private IPv4    Public IPv6    Memory    VCPUs    Disk    Region    Image                     VPC UUID    Status    Tags    Features         Volumes
303895698    dummy-droplet                                                  1024      1        25      tor1      Ubuntu 18.04 (LTS) x64                new               droplet_agent    
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl compute droplet delete 303895698
Warning: Are you sure you want to delete this Droplet? (y/N) ? y
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/thomives/my-static-website]
bd338ad13589: Preparing 
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Waiting 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
unauthorized: authentication required
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ doctl registry login
Logging Docker in to registry.digitalocean.com
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/thomives/my-static-website]
bd338ad13589: Preparing 
cfa816e8fb2f: Preparing 
33e3df466e11: Preparing 
747b7a567071: Preparing 
57d3fc88cb3f: Preparing 
53ae81198b64: Waiting 
58354abe5f0e: Waiting 
ad6562704f37: Waiting 
unauthorized: authentication required
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker ps -a
CONTAINER ID   IMAGE               COMMAND                  CREATED          STATUS          PORTS                                     NAMES
9a0e5f407ca7   my_static_website   "/docker-entrypoint.…"   38 minutes ago   Up 38 minutes   0.0.0.0:49153->80/tcp, :::49153->80/tcp   practical_pasteur
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ docker images
Got permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Get "http://%2Fvar%2Frun%2Fdocker.sock/v1.24/images/json": dial unix /var/run/docker.sock: connect: permission denied
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY                                                            TAG       IMAGE ID       CREATED             SIZE
thomives/my-static-website                                            latest    698ed099a0c7   37 minutes ago      142MB
registry.digitalocean.com/thom-ives-docr/thomives/my-static-website   latest    698ed099a0c7   37 minutes ago      142MB
my_static_website                                                     latest    c46ed5ea4700   About an hour ago   142MB
nginx                                                                 latest    0e901e68141f   2 weeks ago         142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker rm 698
Error: No such container: 698
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker rmi 698
Error response from daemon: conflict: unable to delete 698ed099a0c7 (must be forced) - image is referenced in multiple repositories
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker rmi -f 698
Untagged: thomives/my-static-website:latest
Untagged: thomives/my-static-website@sha256:19064ad5429e1eb86e2d7ef3e5edc7c0470b8f8c48cbe00f3a9ce7452f6f16f3
Untagged: registry.digitalocean.com/thom-ives-docr/thomives/my-static-website:latest
Deleted: sha256:698ed099a0c764c8cf72d2e4099b14c5b23ace45b567ab0dfcb87d2039fb2312
Deleted: sha256:b97fd83b1d5b091ebaef2903688e1c3686455e8735b1b75ed8d0d105d8b40d12
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker images
REPOSITORY          TAG       IMAGE ID       CREATED             SIZE
my_static_website   latest    c46ed5ea4700   About an hour ago   142MB
nginx               latest    0e901e68141f   2 weeks ago         142MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo doctl registry login
Logging Docker in to registry.digitalocean.com
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker tag my_static_website registry.digitalocean.com/thom-ives-docr/my_static_website
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ sudo docker push registry.digitalocean.com/thom-ives-docr/my_static_website
Using default tag: latest
The push refers to repository [registry.digitalocean.com/thom-ives-docr/my_static_website]
cfa816e8fb2f: Pushed 
33e3df466e11: Pushed 
747b7a567071: Pushed 
57d3fc88cb3f: Pushed 
53ae81198b64: Pushed 
58354abe5f0e: Pushed 
ad6562704f37: Pushed 
latest: digest: sha256:b67e7662f8504a55853b2bb9b059ead4ba7fc8472745ca99924541da41cca04e size: 1777
thom@thom-PT5610:~/DagsHub_Repos/Docker_Work/My_Docker_Notes/Docker_Mastery/4_Docker_Served_Static_Website$ 


## Command Line Stuff 2 - doctl

ssh root@137.184.190.68

root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap install doctl
doctl v1.76.2 from DigitalOcean✓ installed
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap connect doctl:ssh-keys :ssh-keys
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap connect doctl:dot-docker
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# ls
bin   dev  home  lib32  libx32      media  opt   root  sbin  srv  tmp  var
boot  etc  lib   lib64  lost+found  mnt    proc  run   snap  sys  usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# cd home
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# mkdir ~/.config
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# ls
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# cd ..
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# ls
bin   dev  home  lib32  libx32      media  opt   root  sbin  srv  tmp  var
boot  etc  lib   lib64  lost+found  mnt    proc  run   snap  sys  usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# cd root
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls
snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls -a
.  ..  .bashrc  .cache  .cloud-locale-test.skip  .config  .profile  .ssh  .wget-hsts  snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... invalid token

Error: Unable to use supplied token to access API: GET https://api.digitalocean.com/v2/account: 401 (request "23e95f94-c
9f6-4430-8e17-ed908bbe7d7f") Unable to authenticate you
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https
://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth list
api-starter-token
default (current)
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Using token [REDACTED_DEAD_TOKEN]

Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth list
api-starter-token
default (current)
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https
://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Email                  Droplet Limit    Email Verified    UUID                                    Status
thom.ives@gmail.com    10               true              19ead020-5ddf-4e58-8edd-704cd1b67783    active
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Email                  Droplet Limit    Email Verified    UUID                                    Status
thom.ives@gmail.com    10               true              19ead020-5ddf-4e58-8edd-704cd1b67783    active
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl compute droplet create --region tor1 --image ubuntu-18-
04-x64 --size s-1vcpu-1gb dummy-droplet
ID           Name             Public IPv4    Private IPv4    Public IPv6    Memory    VCPUs    Disk    Region    Image  
                   VPC UUID    Status    Tags    Features         Volumes
303890287    dummy-droplet                                                  1024      1        25      tor1      Ubuntu 
18.04 (LTS) x64                new               droplet_agent    
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl compute droplet delete 303890287
Warning: Are you sure you want to delete this Droplet? (y/N) ? y
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl registry login
Logging Docker in to registry.digitalocean.com
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Error response from daemon: No such image: thomives/my-static-website:latest
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ^C
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls
snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls -a
.  ..  .bash_history  .bashrc  .cache  .cloud-locale-test.skip  .config  .docker  .profile  .ssh  .wget-hsts  snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker pull https://hub.docker.com/r/thomives/my-static-website
invalid reference format
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker pull registry.digitalocean.com/thom-ives-docr/my_static_website:latest
latest: Pulling from thom-ives-docr/my_static_website
42c077c10790: Pull complete 
62c70f376f6a: Pull complete 
915cc9bd79c2: Pull complete 
75a963e94de0: Pull complete 
7b1fab684d70: Pull complete 
db24d06d5af4: Pull complete 
94f3fd1fb728: Pull complete 
Digest: sha256:b67e7662f8504a55853b2bb9b059ead4ba7fc8472745ca99924541da41cca04e
Status: Downloaded newer image for registry.digitalocean.com/thom-ives-docr/my_static_website:latest
registry.digitalocean.com/thom-ives-docr/my_static_website:latest
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker images
REPOSITORY                                                   TAG       IMAGE ID       CREATED        SIZE
registry.digitalocean.com/thom-ives-docr/my_static_website   latest    c46ed5ea4700   2 hours ago    142MB
hello-world                                                  latest    feb5d9fea6a5   8 months ago   13.3kB
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rmi feb
Error response from daemon: conflict: unable to delete feb5d9fea6a5 (must be forced) - image is being used by stopped container e22e75dc22ea
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rmi -f feb
Untagged: hello-world:latest
Untagged: hello-world@sha256:80f31da1ac7b312ba29d65080fddf797dd76acfb870e677f390d5acba9741b17
Deleted: sha256:feb5d9fea6a5e9606aa995e879d862b825965ba48de054caab5ef356dc6b3412
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker images
REPOSITORY                                                   TAG       IMAGE ID       CREATED       SIZE
registry.digitalocean.com/thom-ives-docr/my_static_website   latest    c46ed5ea4700   2 hours ago   142MB
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker ps -a
CONTAINER ID   IMAGE          COMMAND    CREATED       STATUS                   PORTS     NAMES
e22e75dc22ea   feb5d9fea6a5   "/hello"   3 hours ago   Exited (0) 3 hours ago             wizardly_kalam
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rm e22
e22
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# xed

Command 'xed' not found, but there are 16 similar ones.

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ^C
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# 


## Command Line Stuff 3 - Docker Run and Build Stuff

[How To Run Nginx in a Docker Container on Ubuntu 14.04](https://www.digitalocean.com/community/tutorials/how-to-run-nginx-in-a-docker-container-on-ubuntu-14-04)

root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap install doctl
doctl v1.76.2 from DigitalOcean✓ installed
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap connect doctl:ssh-keys :ssh-keys
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# sudo snap connect doctl:dot-docker
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# ls
bin   dev  home  lib32  libx32      media  opt   root  sbin  srv  tmp  var
boot  etc  lib   lib64  lost+found  mnt    proc  run   snap  sys  usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# cd home
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# mkdir ~/.config
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# ls
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# cd ..
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# ls
bin   dev  home  lib32  libx32      media  opt   root  sbin  srv  tmp  var
boot  etc  lib   lib64  lost+found  mnt    proc  run   snap  sys  usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# cd root
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls
snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls -a
.  ..  .bashrc  .cache  .cloud-locale-test.skip  .config  .profile  .ssh  .wget-hsts  snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... invalid token

Error: Unable to use supplied token to access API: GET https://api.digitalocean.com/v2/account: 401 (request "23e95f94-c
9f6-4430-8e17-ed908bbe7d7f") Unable to authenticate you
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https
://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth list
api-starter-token
default (current)
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init --context api-starter-token
Using token [REDACTED_DEAD_TOKEN]

Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth list
api-starter-token
default (current)
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Error: Unable to initialize DigitalOcean API client: access token is required. (hint: run 'doctl auth init')
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl auth init
Please authenticate doctl for use with your DigitalOcean account. You can generate a token in the control panel at https
://cloud.digitalocean.com/account/api/tokens

Enter your access token: 
Validating token... OK

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Email                  Droplet Limit    Email Verified    UUID                                    Status
thom.ives@gmail.com    10               true              19ead020-5ddf-4e58-8edd-704cd1b67783    active
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl account get
Email                  Droplet Limit    Email Verified    UUID                                    Status
thom.ives@gmail.com    10               true              19ead020-5ddf-4e58-8edd-704cd1b67783    active
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl compute droplet create --region tor1 --image ubuntu-18-
04-x64 --size s-1vcpu-1gb dummy-droplet
ID           Name             Public IPv4    Private IPv4    Public IPv6    Memory    VCPUs    Disk    Region    Image  
                   VPC UUID    Status    Tags    Features         Volumes
303890287    dummy-droplet                                                  1024      1        25      tor1      Ubuntu 
18.04 (LTS) x64                new               droplet_agent    
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl compute droplet delete 303890287
Warning: Are you sure you want to delete this Droplet? (y/N) ? y
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# doctl registry login
Logging Docker in to registry.digitalocean.com
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# sudo docker tag thomives/my-static-website registry.digitalocean.com/thom-ives-docr/thomives/my-static-website
Error response from daemon: No such image: thomives/my-static-website:latest
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ^C
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls
snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls -a
.  ..  .bash_history  .bashrc  .cache  .cloud-locale-test.skip  .config  .docker  .profile  .ssh  .wget-hsts  snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker pull https://hub.docker.com/r/thomives/my-static-website
invalid reference format
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker pull registry.digitalocean.com/thom-ives-docr/my_static_website:latest
latest: Pulling from thom-ives-docr/my_static_website
42c077c10790: Pull complete 
62c70f376f6a: Pull complete 
915cc9bd79c2: Pull complete 
75a963e94de0: Pull complete 
7b1fab684d70: Pull complete 
db24d06d5af4: Pull complete 
94f3fd1fb728: Pull complete 
Digest: sha256:b67e7662f8504a55853b2bb9b059ead4ba7fc8472745ca99924541da41cca04e
Status: Downloaded newer image for registry.digitalocean.com/thom-ives-docr/my_static_website:latest
registry.digitalocean.com/thom-ives-docr/my_static_website:latest
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker images
REPOSITORY                                                   TAG       IMAGE ID       CREATED        SIZE
registry.digitalocean.com/thom-ives-docr/my_static_website   latest    c46ed5ea4700   2 hours ago    142MB
hello-world                                                  latest    feb5d9fea6a5   8 months ago   13.3kB
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rmi feb
Error response from daemon: conflict: unable to delete feb5d9fea6a5 (must be forced) - image is being used by stopped container e22e75dc22ea
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rmi -f feb
Untagged: hello-world:latest
Untagged: hello-world@sha256:80f31da1ac7b312ba29d65080fddf797dd76acfb870e677f390d5acba9741b17
Deleted: sha256:feb5d9fea6a5e9606aa995e879d862b825965ba48de054caab5ef356dc6b3412
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker images
REPOSITORY                                                   TAG       IMAGE ID       CREATED       SIZE
registry.digitalocean.com/thom-ives-docr/my_static_website   latest    c46ed5ea4700   2 hours ago   142MB
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker ps -a
CONTAINER ID   IMAGE          COMMAND    CREATED       STATUS                   PORTS     NAMES
e22e75dc22ea   feb5d9fea6a5   "/hello"   3 hours ago   Exited (0) 3 hours ago             wizardly_kalam
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker rm e22
e22
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# xed

Command 'xed' not found, but there are 16 similar ones.

root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ^C
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# ls
snap
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# cd ..
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# ls
bin  boot  dev  etc  home  lib  lib32  lib64  libx32  lost+found  media  mnt  opt  proc  root  run  sbin  snap  srv  sys  tmp  usr  var
root@ubuntu-droplet-1-simple-static-website-thru-docker:/# cd home
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# ls
static_website
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# cd static_website/
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# ls
Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker images
REPOSITORY                                                   TAG       IMAGE ID       CREATED       SIZE
registry.digitalocean.com/thom-ives-docr/my_static_website   latest    c46ed5ea4700   2 hours ago   142MB
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rmi c46
Untagged: registry.digitalocean.com/thom-ives-docr/my_static_website:latest
Untagged: registry.digitalocean.com/thom-ives-docr/my_static_website@sha256:b67e7662f8504a55853b2bb9b059ead4ba7fc8472745ca99924541da41cca04e
Deleted: sha256:c46ed5ea4700cd361c5fd1d7feec11fa42fa4e4cbab807df9217b07c071fd746
Deleted: sha256:f7d198322cf123cda5dfd10d29f13c11025c7e7689ee0732ee506a1ee3389c57
Deleted: sha256:1e877fb1acf761377390ab38bbad050a1d5296f1b4f51878c2695d4ecdb98c62
Deleted: sha256:834e54d50f731515065370d1c15f0ed47d2f7b6a7b0452646db80f14ace9b8de
Deleted: sha256:d28ca7ee17ff94497071d5c075b4099a4f2c950a3471fc49bdf9876227970b24
Deleted: sha256:096f97ba95539883af393732efac02acdd0e2ae587a5479d97065b64b4eded8c
Deleted: sha256:de7e3b2a7430261fde88313fbf784a63c2229ce369b9116053786845c39058d5
Deleted: sha256:ad6562704f3759fb50f0d3de5f80a38f65a85e709b77fd24491253990f30b6be
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 1.5s (7/7) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 260B                                                                                                                                                            0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.1s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 1.3s
 => CANCELED [1/3] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                         0.1s
 => => resolve docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => => sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514 1.86kB / 1.86kB                                                                                                  0.0s
 => => sha256:0e901e68141fd02f237cf63eb842529f8a9500636a9419e3cf4fb986b8fe3d5d 7.66kB / 7.66kB                                                                                                  0.0s
 => => sha256:25dedae0aceb6b4fe5837a0acbacc6580453717f126a095aa05a3c6fcea14dd4 1.57kB / 1.57kB                                                                                                  0.0s
 => [internal] load build context                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => CACHED [2/3] WORKDIR /usr/share/nginx/html                                                                                                                                                  0.0s
 => ERROR [3/3] COPY Hello_Docker.html /usr/share/nginx/html                                                                                                                                    0.0s
------
 > [3/3] COPY Hello_Docker.html /usr/share/nginx/html:
------
Dockerfile:5
--------------------
   3 |     
   4 |     WORKDIR /usr/share/nginx/html
   5 | >>> COPY Hello_Docker.html /usr/share/nginx/html
   6 |     
   7 |     CMD cd /usr/share/nginx/html && sed -e s/Friend/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
--------------------
error: failed to solve: failed to compute cache key: failed to calculate checksum of ref moby::xk6s1rylipweoylxg76wwbt3i: "/Hello_Docker.html": not found
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 5.9s (8/8) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 260B                                                                                                                                                            0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.4s
 => [1/3] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  5.3s
 => => resolve docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => => sha256:0e901e68141fd02f237cf63eb842529f8a9500636a9419e3cf4fb986b8fe3d5d 7.66kB / 7.66kB                                                                                                  0.0s
 => => sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514 1.86kB / 1.86kB                                                                                                  0.0s
 => => sha256:25dedae0aceb6b4fe5837a0acbacc6580453717f126a095aa05a3c6fcea14dd4 1.57kB / 1.57kB                                                                                                  0.0s
 => => sha256:42c077c10790d51b6f75c4eb895cbd4da37558f7215b39cbf64c46b288f89bda 31.38MB / 31.38MB                                                                                                0.6s
 => => sha256:62c70f376f6a97b1b1f970100583b01740ee4d0f1305226880d7f1624e425b9b 25.35MB / 25.35MB                                                                                                0.6s
 => => sha256:915cc9bd79c2262c322fb536ab56f19e551e71044aa2f80ab964cb15ea5e3ed4 601B / 601B                                                                                                      0.5s
 => => sha256:75a963e94de04fe56dda9d3e3235bddbb34ea47d8f426acebf260ac24ef91f81 893B / 893B                                                                                                      0.6s
 => => extracting sha256:42c077c10790d51b6f75c4eb895cbd4da37558f7215b39cbf64c46b288f89bda                                                                                                       2.4s
 => => sha256:db24d06d5af41a56ab5e579ad26c71b7c0e35c6b11fd36015cb5e98df881d025 1.40kB / 1.40kB                                                                                                  0.7s
 => => sha256:7b1fab684d70a138987d1539434eaa1d46f5e1b07cc8ee363cb31d251e048187 667B / 667B                                                                                                      0.7s
 => => extracting sha256:62c70f376f6a97b1b1f970100583b01740ee4d0f1305226880d7f1624e425b9b                                                                                                       1.4s
 => => extracting sha256:915cc9bd79c2262c322fb536ab56f19e551e71044aa2f80ab964cb15ea5e3ed4                                                                                                       0.0s
 => => extracting sha256:75a963e94de04fe56dda9d3e3235bddbb34ea47d8f426acebf260ac24ef91f81                                                                                                       0.0s
 => => extracting sha256:7b1fab684d70a138987d1539434eaa1d46f5e1b07cc8ee363cb31d251e048187                                                                                                       0.0s
 => => extracting sha256:db24d06d5af41a56ab5e579ad26c71b7c0e35c6b11fd36015cb5e98df881d025                                                                                                       0.0s
 => [internal] load build context                                                                                                                                                               0.0s
 => => transferring context: 596B                                                                                                                                                               0.0s
 => [2/3] WORKDIR /usr/share/nginx/html                                                                                                                                                         0.1s
 => [3/3] COPY Hello_Docker.html /usr/share/nginx/html                                                                                                                                          0.1s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:972ff8809c6555102ec63e94ecadc7a82ee27208c8e039965d5b25b135351b90                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -d -P my_static_website
Unable to find image 'my_static_website:latest' locally
docker: Error response from daemon: pull access denied for my_static_website, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
See 'docker run --help'.
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -d -P website:0.1
f6d6ce8ee31049ea9ef36743653aa51d4b8a48a22f5a50862324c2041c943c19
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED              STATUS              PORTS                                     NAMES
f6d6ce8ee310   website:0.1   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:32768->80/tcp, :::32768->80/tcp   vigilant_chaplygin
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# uname -r
5.4.0-107-generic
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker stop f6d
f6d
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -p 80:80 -d -P website:0.1
83884d0d4059d4068f5731151ea4e21505de14aba7b1359da6e677c6f9594486
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                               NAMES
83884d0d4059   website:0.1   "/docker-entrypoint.…"   5 seconds ago   Up 4 seconds   0.0.0.0:80->80/tcp, :::80->80/tcp   epic_leakey
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED              STATUS              PORTS                               NAMES
83884d0d4059   website:0.1   "/docker-entrypoint.…"   About a minute ago   Up About a minute   0.0.0.0:80->80/tcp, :::80->80/tcp   epic_leakey
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker images
REPOSITORY   TAG       IMAGE ID       CREATED          SIZE
website      0.1       972ff8809c65   48 minutes ago   142MB
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rmi -f 972
Error response from daemon: conflict: unable to delete 972ff8809c65 (cannot be forced) - image is being used by running container 83884d0d4059
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker stop 838
838
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rmi -f 972
Untagged: website:0.1
Deleted: sha256:972ff8809c6555102ec63e94ecadc7a82ee27208c8e039965d5b25b135351b90
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps -a
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS                        PORTS     NAMES
83884d0d4059   972ff8809c65   "/docker-entrypoint.…"   8 minutes ago    Exited (137) 13 seconds ago             epic_leakey
f6d6ce8ee310   972ff8809c65   "/docker-entrypoint.…"   48 minutes ago   Exited (137) 16 minutes ago             vigilant_chaplygin
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rm 838
838
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rm f6d
f6d


root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.9s (8/8) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.1s
 => => transferring dockerfile: 260B                                                                                                                                                            0.1s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.8s
 => [1/3] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => [internal] load build context                                                                                                                                                               0.0s
 => => transferring context: 39B                                                                                                                                                                0.0s
 => CACHED [2/3] WORKDIR /usr/share/nginx/html                                                                                                                                                  0.0s
 => CACHED [3/3] COPY Hello_Docker.html /usr/share/nginx/html                                                                                                                                   0.0s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:972ff8809c6555102ec63e94ecadc7a82ee27208c8e039965d5b25b135351b90                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -p 80:80 -d -P website:0.1
dfe46fa2b2e7705d0c811d1093758388e5e36ddd59c1feae0f38aeb1881af298
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# FRIEND
FRIEND: command not found
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# $FRIEND
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# printenv
SHELL=/bin/bash
PWD=/home/static_website
LOGNAME=root
XDG_SESSION_TYPE=tty
MOTD_SHOWN=pam
HOME=/root
LANG=C.UTF-8
LS_COLORS=rs=0:di=01;34:ln=01;36:mh=00:pi=40;33:so=01;35:do=01;35:bd=40;33;01:cd=40;33;01:or=40;31;01:mi=00:su=37;41:sg=30;43:ca=30;41:tw=30;42:ow=34;42:st=37;44:ex=01;32:*.tar=01;31:*.tgz=01;31:*.arc=01;31:*.arj=01;31:*.taz=01;31:*.lha=01;31:*.lz4=01;31:*.lzh=01;31:*.lzma=01;31:*.tlz=01;31:*.txz=01;31:*.tzo=01;31:*.t7z=01;31:*.zip=01;31:*.z=01;31:*.dz=01;31:*.gz=01;31:*.lrz=01;31:*.lz=01;31:*.lzo=01;31:*.xz=01;31:*.zst=01;31:*.tzst=01;31:*.bz2=01;31:*.bz=01;31:*.tbz=01;31:*.tbz2=01;31:*.tz=01;31:*.deb=01;31:*.rpm=01;31:*.jar=01;31:*.war=01;31:*.ear=01;31:*.sar=01;31:*.rar=01;31:*.alz=01;31:*.ace=01;31:*.zoo=01;31:*.cpio=01;31:*.7z=01;31:*.rz=01;31:*.cab=01;31:*.wim=01;31:*.swm=01;31:*.dwm=01;31:*.esd=01;31:*.jpg=01;35:*.jpeg=01;35:*.mjpg=01;35:*.mjpeg=01;35:*.gif=01;35:*.bmp=01;35:*.pbm=01;35:*.pgm=01;35:*.ppm=01;35:*.tga=01;35:*.xbm=01;35:*.xpm=01;35:*.tif=01;35:*.tiff=01;35:*.png=01;35:*.svg=01;35:*.svgz=01;35:*.mng=01;35:*.pcx=01;35:*.mov=01;35:*.mpg=01;35:*.mpeg=01;35:*.m2v=01;35:*.mkv=01;35:*.webm=01;35:*.ogm=01;35:*.mp4=01;35:*.m4v=01;35:*.mp4v=01;35:*.vob=01;35:*.qt=01;35:*.nuv=01;35:*.wmv=01;35:*.asf=01;35:*.rm=01;35:*.rmvb=01;35:*.flc=01;35:*.avi=01;35:*.fli=01;35:*.flv=01;35:*.gl=01;35:*.dl=01;35:*.xcf=01;35:*.xwd=01;35:*.yuv=01;35:*.cgm=01;35:*.emf=01;35:*.ogv=01;35:*.ogx=01;35:*.aac=00;36:*.au=00;36:*.flac=00;36:*.m4a=00;36:*.mid=00;36:*.midi=00;36:*.mka=00;36:*.mp3=00;36:*.mpc=00;36:*.ogg=00;36:*.ra=00;36:*.wav=00;36:*.oga=00;36:*.opus=00;36:*.spx=00;36:*.xspf=00;36:

SSH_CONNECTION=159.118.152.110 39812 137.184.190.68 22
LESSCLOSE=/usr/bin/lesspipe %s %s
XDG_SESSION_CLASS=user
TERM=xterm-256color
LESSOPEN=| /usr/bin/lesspipe %s
USER=root
SHLVL=1
XDG_SESSION_ID=253
XDG_RUNTIME_DIR=/run/user/0
SSH_CLIENT=159.118.152.110 39812 22
XDG_DATA_DIRS=/usr/local/share:/usr/share:/var/lib/snapd/desktop
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/0/bus
SSH_TTY=/dev/pts/1
_=/usr/bin/printenv
OLDPWD=/home
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# echo $FRIEND

root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
FROM nginx
ENV FRIEND="Thom"

WORKDIR /usr/share/nginx/html
COPY Hello_Docker.html /usr/share/nginx/html

CMD cd /usr/share/nginx/html && sed -e s/Friend/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps -a
CONTAINER ID   IMAGE         COMMAND                  CREATED         STATUS         PORTS                               NAMES
dfe46fa2b2e7   website:0.1   "/docker-entrypoint.…"   8 minutes ago   Up 8 minutes   0.0.0.0:80->80/tcp, :::80->80/tcp   sweet_pike
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker stop dfe
dfe
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rm dfe
dfe
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker images
REPOSITORY   TAG       IMAGE ID       CREATED             SIZE
website      0.1       972ff8809c65   About an hour ago   142MB
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rm 972
Error response from daemon: No such container: 972
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker rmi 972
Untagged: website:0.1
Deleted: sha256:972ff8809c6555102ec63e94ecadc7a82ee27208c8e039965d5b25b135351b90
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
ENV FRIEND="Thom"
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.1s (2/2) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 55B                                                                                                                                                             0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
Dockerfile:1
--------------------
   1 | >>> ENV FRIEND="Thom"
   2 |     
--------------------
error: failed to solve: no build stage in current context
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# echo $FRIEND

root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# FRIEND="Thom"
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# echo $FRIEND
Thom
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
FROM nginx
ENV FRIEND="Thom"
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.9s (5/5) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 66B                                                                                                                                                             0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.8s
 => CACHED [1/1] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                           0.0s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:4058cebd645635b5c1305c89bc704ef3fa342a7044810f57c3be03eb9913d059                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# echo $FRIEND
Thom
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
FROM nginx
ENV FRIEND="Thom"
WORKDIR /usr/share/nginx/html
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.4s (6/6) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 96B                                                                                                                                                             0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.4s
 => [1/2] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => CACHED [2/2] WORKDIR /usr/share/nginx/html                                                                                                                                                  0.0s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:ab01b6d18e01611b79dd76b107ebaab5a318d2ede527682e46138545a4f0f285                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# echo $FRIEND
Thom
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cd /usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr# ls
bin  games  include  lib  lib32  lib64  libexec  libx32  local  sbin  share  src
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr# cd share
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# ls
GConf         base-passwd      consolefonts  dpkg      glib-2.0               iptables           licenses  misc                    perl                python3         terminfo                 zsh
ModemManager  bash-completion  consoletrans  file      gnupg                  iso-codes          lintian   nano                    perl5               readline        ubuntu-release-upgrader
PackageKit    binfmts          cryptsetup    finalrd   groff                  java               locale    netplan                 pixmaps             rsync           ufw
X11           bug              dbus-1        fish      grub                   keyrings           locales   open-vm-tools           pkgconfig           rsyslog         unattended-upgrades
adduser       byobu            debconf       fwupd     grub-gfxpayload-lists  landscape          man       openssh                 plymouth            screen          update-notifier
alsa          ca-certificates  debianutils   gcc       hal                    language-selector  man-db    os-prober               polkit-1            secureboot      usb_modeswitch
applications  calendar         dict          gdb       i18n                   language-support   mdadm     package-data-downloads  popularity-contest  sensible-utils  vim
apport        cmake            distro-info   gettext   icons                  language-tools     menu      pam                     publicsuffix        sounds          xml
awk           common-licenses  doc           git-core  info                   libc-bin           metainfo  pam-configs             pyshared            systemd         zoneinfo
base-files    console-setup    doc-base      gitweb    initramfs-tools        libdrm             mime      pastebin.d              python-apt          tabset          zoneinfo-icu
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# cd /home
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# ls
static_website
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home# cd static_website/
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# ls
Dockerfile  Hello_Docker.html
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
FROM nginx
ENV FRIEND="Thom"
RUN makedir /usr/share/nginx/html
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 1.5s (5/5) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 100B                                                                                                                                                            0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.1s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.7s
 => CACHED [1/2] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                           0.0s
 => ERROR [2/2] RUN makedir /usr/share/nginx/html                                                                                                                                               0.7s
------
 > [2/2] RUN makedir /usr/share/nginx/html:
#0 0.645 /bin/sh: 1: makedir: not found
------
Dockerfile:3
--------------------
   1 |     FROM nginx
   2 |     ENV FRIEND="Thom"
   3 | >>> RUN makedir /usr/share/nginx/html
   4 |     
--------------------
error: failed to solve: process "/bin/sh -c makedir /usr/share/nginx/html" did not complete successfully: exit code: 127
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Dockerfile
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.9s (5/5) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.0s
 => => transferring dockerfile: 98B                                                                                                                                                             0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.4s
 => CACHED [1/2] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                           0.0s
 => ERROR [2/2] RUN mkdir /usr/share/nginx/html                                                                                                                                                 0.5s
------                                                                                                                                                                                               
 > [2/2] RUN mkdir /usr/share/nginx/html:
#0 0.405 mkdir: cannot create directory '/usr/share/nginx/html': File exists
------
Dockerfile:3
--------------------
   1 |     FROM nginx
   2 |     ENV FRIEND="Thom"
   3 | >>> RUN mkdir /usr/share/nginx/html
   4 |     
--------------------
error: failed to solve: process "/bin/sh -c mkdir /usr/share/nginx/html" did not complete successfully: exit code: 1
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cd /usr
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr# cd share
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# ls
GConf         base-passwd      consolefonts  dpkg      glib-2.0               iptables           licenses  misc                    perl                python3         terminfo                 zsh
ModemManager  bash-completion  consoletrans  file      gnupg                  iso-codes          lintian   nano                    perl5               readline        ubuntu-release-upgrader
PackageKit    binfmts          cryptsetup    finalrd   groff                  java               locale    netplan                 pixmaps             rsync           ufw
X11           bug              dbus-1        fish      grub                   keyrings           locales   open-vm-tools           pkgconfig           rsyslog         unattended-upgrades
adduser       byobu            debconf       fwupd     grub-gfxpayload-lists  landscape          man       openssh                 plymouth            screen          update-notifier
alsa          ca-certificates  debianutils   gcc       hal                    language-selector  man-db    os-prober               polkit-1            secureboot      usb_modeswitch
applications  calendar         dict          gdb       i18n                   language-support   mdadm     package-data-downloads  popularity-contest  sensible-utils  vim
apport        cmake            distro-info   gettext   icons                  language-tools     menu      pam                     publicsuffix        sounds          xml
awk           common-licenses  doc           git-core  info                   libc-bin           metainfo  pam-configs             pyshared            systemd         zoneinfo
base-files    console-setup    doc-base      gitweb    initramfs-tools        libdrm             mime      pastebin.d              python-apt          tabset          zoneinfo-icu
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# cd nginx
-bash: cd: nginx: No such file or directory
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# cat Dockerfile
cat: Dockerfile: No such file or directory
root@ubuntu-droplet-1-simple-static-website-thru-docker:/usr/share# cd /home/static_website/
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# cat Dockerfile
FROM nginx
ENV FRIEND="Thom"

WORKDIR /usr/share/nginx/html
COPY Hello_Docker.html /usr/share/nginx/html

CMD cd /usr/share/nginx/html && sed -e s/Friend/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 0.9s (8/8) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.1s
 => => transferring dockerfile: 260B                                                                                                                                                            0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.7s
 => [1/3] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => [internal] load build context                                                                                                                                                               0.0s
 => => transferring context: 39B                                                                                                                                                                0.0s
 => CACHED [2/3] WORKDIR /usr/share/nginx/html                                                                                                                                                  0.0s
 => CACHED [3/3] COPY Hello_Docker.html /usr/share/nginx/html                                                                                                                                   0.0s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:972ff8809c6555102ec63e94ecadc7a82ee27208c8e039965d5b25b135351b90                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -p 80:80 -d -P website:0.1
993c895d8859dd8797a9339bccede8515ee26ae2887e82ddeb86267fab9a6ba3
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# ls
Dockerfile  Hello_Docker.html
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# nano Hello_Docker.html
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker stop website:0.1
Error response from daemon: No such container: website:0.1
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker ps
CONTAINER ID   IMAGE         COMMAND                  CREATED        STATUS        PORTS                               NAMES
993c895d8859   website:0.1   "/docker-entrypoint.…"   14 hours ago   Up 14 hours   0.0.0.0:80->80/tcp, :::80->80/tcp   affectionate_hopper
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker stop 993
993
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker build -t website:0.1 .
[+] Building 1.0s (8/8) FINISHED                                                                                                                                                                     
 => [internal] load build definition from Dockerfile                                                                                                                                            0.1s
 => => transferring dockerfile: 260B                                                                                                                                                            0.0s
 => [internal] load .dockerignore                                                                                                                                                               0.0s
 => => transferring context: 2B                                                                                                                                                                 0.0s
 => [internal] load metadata for docker.io/library/nginx:latest                                                                                                                                 0.8s
 => [1/3] FROM docker.io/library/nginx@sha256:2bcabc23b45489fb0885d69a06ba1d648aeda973fae7bb981bafbb884165e514                                                                                  0.0s
 => [internal] load build context                                                                                                                                                               0.0s
 => => transferring context: 629B                                                                                                                                                               0.0s
 => CACHED [2/3] WORKDIR /usr/share/nginx/html                                                                                                                                                  0.0s
 => [3/3] COPY Hello_Docker.html /usr/share/nginx/html                                                                                                                                          0.1s
 => exporting to image                                                                                                                                                                          0.0s
 => => exporting layers                                                                                                                                                                         0.0s
 => => writing image sha256:b42437dc3361ba1b10a82f588c0655f0220db9892f31cb52582c725efec0cb55                                                                                                    0.0s
 => => naming to docker.io/library/website:0.1                                                                                                                                                  0.0s
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# docker run -p 80:80 -d -P website:0.1
e85fe9a06944b42a9d127ee427d424e1e5da5ea605988749ef463c8658184082
root@ubuntu-droplet-1-simple-static-website-thru-docker:/home/static_website# 


## Launch It

http://137.184.190.68/index.html

# Summary

That was WAY MORE FUN than we should be allowed to have!
But we had it anyway.
Next step?
Let' grow the abilities of our Dockerized website in the wild.
