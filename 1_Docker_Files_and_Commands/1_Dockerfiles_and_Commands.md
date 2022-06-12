# Docker Images, Containers, Commands, and Dockerfiles

![Docker Logo](../Docker_Logo.png)


From the [Docker site](https://www.docker.com/resources/what-container/) ...

> Available for both Linux and Windows-based applications, containerized software will always run the same, regardless of the infrastructure. Containers isolate software from its environment and ensure that it works uniformly despite differences for instance between development and staging.

## What Is A Docker Image

Again, from the [Docker site](https://www.docker.com/resources/what-container/).

> A Docker container image is a lightweight, standalone, __executable__ package of software that includes everything needed to run an application: code, runtime, system tools, system libraries and settings.

The main point is that images once started in Docker engine and running in a Docker container will always run the same no matter what hardware they are run on. The container runs it's own file system, and this provides the greatest source of isolation to ensure this constant operation.

AND if you run multiple containers, they are all isolated from one another UNLESS you design a way for them to interact.

## What Is A Docker Container

Also from the [Docker Site](https://www.docker.com/resources/what-container/)

> A container is a standard unit of software that packages up code and all its dependencies so the application runs quickly and reliably from one computing environment to another. 

and 

> Container images become containers at runtime and in the case of Docker containers – images become containers when they run on Docker Engine. 

# Docker Commands

Some common docker commands that you'd want to keep handy are:

| Command | Explanation |
| --- | --- |
| `docker –version` | reports the currently installed version of docker |
| `docker pull <image_name>` | pulls image_name from docker repository such as hub.docker.com |
| `docker build -t image_tagname dockerfile_dir` | build a docker container named `tagname` with `-t image_tagname`<br>using file named `Dockerfile` in directory `dockerfile_dir`<br>Example: `docker build -t my_container_name .`, where `.` specifies the current directory<br>The `image_tagname` is handy for having slightly different versions using the same `Dockerfile` |
| `docker ps` | returns a list of the running docker containers. Add `-a` to show all running and non-running containers |
| `docker run -it <container_name> first_command` | run container_name, interactively, and run first_command in it<br>NOTE: You do NOT need to use `-it` or `first_command`. You could just run `docker run <container_name>` |
| `docker exec -it <container_name> first_command` | much like the run previous run command, but used to access an already running container |
| `docker image ls` | returns a list of all Docker images on your computer |
| `docker stop <container_id>` | stops a running container specified by the container's id |
| `docker kill <container_id>` | kills a running container when you don't want to wait for a typical shutdown process |
| `docker commit <container_id> <user_name/image_name>` | creates a new image of an edited container on your local computer |
| `docker login` | login to your account on the docker hub repository; you can create a free account if you do not have one |
| `docker push <user_name/image_name>` | used to push an image of yours to your docker hub repository |
| `docker images` | lists all the locally stored docker images |
| `docker rm <container_id>` | used to delete __stopped__ containers |
| `docker rmi <image_id>` | used to delete images from your local computer storage |

See also [Top 15 Docker Commands – Docker Commands Tutorial](https://www.edureka.co/blog/docker-commands/).

# Dockerfiles

A Dockerfile contain instructions for building images.

From [Dockerfile reference](https://docs.docker.com/engine/reference/builder/), 

> Docker can build images automatically by reading the instructions from a Dockerfile. A Dockerfile is a text document that contains all the commands a user could call on the command line to assemble an image. Using `docker build` users can create an automated build that executes several command-line instructions in succession.

## Dockerfile Commands

The Dockerfile commands in the table below are very common and will serve most of your Dockerfile needs.
There are more Dockerfile commands that these though.

| Command | Explanation |
| --- | --- |
| `FROM docker_image_name` | creates an initial layer FROM an existing image |
| `WORKDIR directory_on_image` | changes the specified directory_on_image to be the working directory |
| `COPY client_file(s) image_file(s)` | COPies files from the client that docker is running on into the image |
| `ADD source image_destination` | Copy files 3 ways:<ol><li>from client storage into image</li><li>moving tarball from client and extracting in image</li><li>from URL into image</li></ol> |
| `RUN command` | runs Linux commands on the image's command line | the Linux commands are run |
| `ENV environment_variable_name=environment_variable_value` |  |
| EXPOSE port_number | tells Docker the port our container will start on |
| USER username | specifies the user that should run the application |
| `ENTRYPOINT command_in_image [options]` | command(s) that will always run when this image launches into a container |
| `CMD command_in_image [options]` | command(s) that are passed to ENTRYPOINT unless overridden during `docker run` on the command line |

For understanding ENTRYPOINT and CMD better and how they relate, I like [THIS](https://stackoverflow.com/a/34245657/996205) StackOverflow answer.

Dockerfile ...

FROM some_image_in_the_cloud_according_to_rules

---

`sudo docker build -t react-app .`

```shell
Sending build context to Docker daemon  1.444MB
Step 1/1 : FROM node:16.14.0-alpine3.15
16.14.0-alpine3.15: Pulling from library/node
3d2430473443: Pull complete 
b60fa0ff74d7: Pull complete 
dc7a390288bd: Pull complete 
33306f9c18eb: Pull complete 
Digest: sha256:2eafdff61134201bb13e452ae5515ac181126d28d91d548b048dab66140adbe6
Status: Downloaded newer image for node:16.14.0-alpine3.15
 ---> beac28f7728d
Successfully built beac28f7728d
Successfully tagged react-app:latest
```

---

`sudo docker images`

OR

`sudo docker image ls`

```shell
REPOSITORY   TAG                  IMAGE ID       CREATED        SIZE
node         16.14.0-alpine3.15   beac28f7728d   2 months ago   110MB
react-app    latest               beac28f7728d   2 months ago   110MB
```

---

`docker run -it react-app`

```shell
Welcome to Node.js v16.14.0.
Type ".help" for more information.
> const x = 1
undefined
> console.log(x)
1
undefined
> 
```

---

`docker run -it react-app sh`

```shell
/ # ls
bin    dev    etc    home   lib    media  mnt    opt    proc   root   run    sbin   srv    sys    tmp    usr    var
/ #
```


