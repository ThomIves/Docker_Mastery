# NGINX Served Static Website In Docker

![Docker Logo](Docker_Logo.png)

Up to this point, we've gone over Docker installation and Docker concepts. 
In the last lesson, we also learned how to simply launch a Docker image straight from a downloaded image off the web in one command line command. 
Docker is very powerful and flexible.
In this lesson, we want to continue the beginner lab and go to the next lesson.
BUT we will also take that next lesson to the next logical level.
Let's start by going back to the [Docker Docs Site](https://docs.docker.com/).

![Docker Docs Site](../3_BEing_a_Docker_User_by_DOing/Docker_Docs_Site.png)

Find this and all the other lessons in this Docker Mastery journey in my [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery) repo on [DagsHub](https://dagshub.com/) - the Cloud Git Repo system for data scientists and machine learning engineers.
Note that you can get a free account on DagsHub.

Let's return to the __Get Started__ area again.
Then we pick the __Samples__ tab.


![Samples](../3_BEing_a_Docker_User_by_DOing/Pick_Samples_Tab.png)


That will take you to the Samples area of the site.


![Samples Area](../3_BEing_a_Docker_User_by_DOing/Samples_Area.png)


From there, let's pick the top item - [Docker for Beginners](https://github.com/docker/labs/tree/master/beginner/).
This will take us back to a GitHub page that has no cloning setup.
The __readme.md__ serves as our launch point for our second _learn_ by _DOing_ lesson.


![Beginner Lab](../3_BEing_a_Docker_User_by_DOing/Docker_Labs_Beginner.png)


In the previous lesson, we looked at my repo [BEing a Docker User by DOing](https://dagshub.com/ThomIves/Docker_Mastery/src/master/3_BEing_a_Docker_User_by_DOing) in my [DagsHub](https://dagshub.com/) repo for [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery).
We went over lesson 1.0 of the Beginner Lab for Docker.

Today we will do the __2.0 Webapps with Docker__ lesson.
After that lesson, we will do a slightly more advanced step.
We will start from our own HTML file and Dockerfile.

## The "Webapps with Docker" Lesson

The steps below are from the __2.0 Webapps with Docker__ lesson.
We only repeat them here for your convenience.
It would be good to follow the steps from the Docker for Beginners repo though.
This next command really does it all.
We will want to modify it for our specific needs.

__NOTE__ that I usually start my commands with `sudo` below, because I am working in Linux.
Your OS likely won't require this unless you are running in Linux.
Just saying.

`sudo docker run --name static-site -e AUTHOR="Your Name" -d -P dockersamples/static-site`

In the above command:
* -d will create a container with the process detached from our terminal
* -P will publish all the exposed container ports to random ports on the Docker host
* -e is how you pass environment variables to the container
* --name allows you to specify a container name
* AUTHOR is the environment variable name and Your Name is the value that you can pass

We are passing in a rich number of options to the `run` command.
To see all `run` options, use the following command at a command line for your OS.

`sudo docker run --help`

Now we want to modify the above example line to our specific needs.

```shell
thom@thom-PT5610:~$ sudo docker run --name static-site -e AUTHOR="Thom Ives" -d -P dockersamples/static-site
[sudo] password for thom:          
Unable to find image 'dockersamples/static-site:latest' locally
latest: Pulling from dockersamples/static-site
fdd5d7827f33: Pull complete 
a3ed95caeb02: Pull complete 
716f7a5f3082: Pull complete 
7b10f03a0309: Pull complete 
aff3ab7e9c39: Pull complete 
Digest: sha256:daa686c61d7d239b7977e72157997489db49f316b9b9af3909d9f10fd28b2dec
Status: Downloaded newer image for dockersamples/static-site:latest
f7fa837ea431def2c8720202d0d8b0233b5cdf7605c1848939674d9f378c6d25
```

With the `-d` option, the terminal will return to our control.
We need to run the following to discover the port on our machine that our new Docker container is serving our static website to.

```shell
thom@thom-PT5610:~$ sudo docker port static-site
443/tcp -> 0.0.0.0:49159
443/tcp -> :::49159
80/tcp -> 0.0.0.0:49160
80/tcp -> :::49160
thom@thom-PT5610:~$ 
```

You'll see later that we can also use `sudo docker ps` to find the port number that we need.
PLEASE do not expect to see the same port numbers for your run.
Remember that the `-P` option created random port numbers for us.
In a web browser, enter the following for a URL - `http://localhost:49160/`.
Nice! We get our Docker served static website from NGINX running in our Docker container!

![Docker NGINX Static Website from Samples](Docker_NGINX_Static_Website_from_Samples.png)

## DOing MORE Ourselves

What I want to learn is how to do this WITHOUT automatically pulling `dockersamples/static-site` from Docker Hub.
This will prepare us for knowing how to launch our own static websites AND MORE.
So let's write our own HTML.
OK, I confess! 
The HTML5 Boilerplate package wrote most of this in VS Code.
I added very little to it and deleted even more.

```html
<!DOCTYPE html>
<html>
    <head>
        <meta charset="utf-8">
        <meta http-equiv="X-UA-Compatible" content="IE=edge">
        <title>Docker NGINX Static Website</title>
        <meta name="description" content="">
        <meta name="viewport" content="width=device-width, initial-scale=1">
        <link rel="stylesheet" href="">
    </head>
    <body>
        <h1>Hi Friend and the Data Science Community</h1>
        <p>This is running in a Docker Container with a base NGINX image!</p>
        <p>More to come ...</p>
    </body>
</html>
```

Now we also need our own `Dockerfile`.
I heavily plagiarized the one from the beginner lab.
It's worth understanding what each step of that `CMD` line is doing.

```dockerfile
FROM nginx
ENV FRIEND="Thom"

WORKDIR /usr/share/nginx/html
COPY Hello_Docker.html /usr/share/nginx/html

CMD cd /usr/share/nginx/html && sed -e s/Friend/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
```

For the CMD line:
1. change the directory to `/usr/share/nginx/html` in the NGINX server (NOTE that NGINX has many layers itself - it's NGINX running on top of a Linux OS layer)
1. `&&` means to only do the next commands IF the previous command was successful
1. `sed -e s/Friend/"$FRIEND"/ Hello_Docker.html` is a fun command - you should study it with a web search - it essentially finds Friend in the html and replaces it with the value for the $FRIEND environment variable
1. direct the `Hello_Docker.html` file to a new file `index.html`
1. `;` indicates the next command
1. learning more about `nginx -g 'daemon off;'` is left as an exercise to the student (I hated reading that when I was an undergrad - NOW I love to write that when I am lazy!)

Now, we can build our static website with our own modified HTML code and `Dockerfile`.
Let's break down this next command a bit.
The `docker build` part is straight forward enough.
The `-t` in case you haven't seen the previous documents in the repo or a LinkedIn post means add the tag_name that follows.

```shell
thom@thom-PT5610:~/Dir_with_Dockerfile$ sudo docker build -t my_static_website .
Sending build context to Docker daemon  8.704kB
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
 ---> Running in 73af5f3adedc
Removing intermediate container 73af5f3adedc
 ---> ad5daeb0c4b5
Step 3/5 : WORKDIR /usr/share/nginx/html
 ---> Running in e69b7a1cd003
Removing intermediate container e69b7a1cd003
 ---> f6e82d92a60d
Step 4/5 : COPY Hello_Docker.html /usr/share/nginx/html
 ---> 7827ed7d7bba
Step 5/5 : CMD cd /usr/share/nginx/html && sed -e s/Docker/"$FRIEND"/ Hello_Docker.html > index.html ; nginx -g 'daemon off;'
 ---> Running in 9cc2c4c8c4ce
Removing intermediate container 9cc2c4c8c4ce
 ---> 5eb55ed8032c
Successfully built 5eb55ed8032c
Successfully tagged my_static_website:latest
```

GREAT! 
It built successfully.
Now we need to run it.
Remember, the `-d` means to detach the run from the terminal that it started it.
The -P is a constructively lazy way to randomly create the port numbers needed to serve the page.

```shell
thom@thom-PT5610:~/Dir_with_Dockerfile$ sudo docker run -d -P my_static_website
6b47bbcce7c43d4b1635d8862f36b4c499ab3cb823b54d218ada6baae275197b
thom@thom-PT5610:~/Dir_with_Dockerfile$
```

Great! 
It's running. 
Now we need to discover the port numbers that were created.
We see that we need http://localhost:49158.

```shell
thom@thom-PT5610:~/image.png$ sudo docker ps
CONTAINER ID   IMAGE               COMMAND                  CREATED         STATUS         PORTS                                     NAMES
f0974b625626   my_static_website   "/docker-entrypoint.…"   4 seconds ago   Up 3 seconds   0.0.0.0:49158->80/tcp, :::49158->80/tcp   elastic_herschel
thom@thom-PT5610:~/image.png$ 
```

BOOM! It worked.
We are a step closer to building our own websites using Docker and NGINX.
We are also a step closer to serving up our own websites using a cloud service such as Digital Ocean or one of those other 3 big cloud services.

![My Docker NGINX Static Website](Docker_NGINX_Static_Website.png)

Book: The Linux Command Line

# Summary

That was MORE FUN than we should be allowed to have!
But let's have it anyway!
Next step?
Let's continue in this lab next time.
Then let's learn enough to put this website up in the wild.
