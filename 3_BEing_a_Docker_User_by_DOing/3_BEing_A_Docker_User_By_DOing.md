# BEing A Docker User By DOing

![Docker Logo](Docker_Logo.png)


If you finished Mosh's Docker course on Code with Mosh, and you are eager to learn more, you only need to go to the [Docker Docs Site](https://docs.docker.com/).
You will find a ton of great materials and launch points there.

![Docker Docs Site](Docker_Docs_Site.png)

Find this and all the other lessons in this Docker Mastery journey in my [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery) repo on [DagsHub](https://dagshub.com/) - the Cloud Git Repo system for data scientists and machine learning engineers.
Note that you can get a free account on DagsHub.

Let's start with the __Get Started__ area.
Then pick the __Samples__ tab.

![Samples](Pick_Samples_Tab.png)

That will take you to the Samples area of the site.

![Samples Area](Samples_Area.png)

From there, let's pick the top item - [Docker for Beginners](https://github.com/docker/labs/tree/master/beginner/).
This will take us to a GitHub page that has no cloning setup - WHAT?!?!
Hey, it's OK.
GitHub is great for sharing information without having to download it, and that is all we need here.
The __readme.md__ file acts as a great HTML launch point for a great set of initial _learn_ by _DOing_ lesson.

![Beginner Lab](Docker_Labs_Beginner.png)

Notice that they have a section for __Setup__.
I encourage you to at least look through it.
One of my earlier Docker PDF posts covered __Docker Concepts and Install__.
Here's a link to the PDF for that in my [DagsHub](https://dagshub.com/) repo [Docker Concepts And Install](https://dagshub.com/ThomIves/Docker_Mastery/src/master/0_Docker_Concepts_and_Install).
Which install guide should you study?
I'd recommend looking at several install guides, so that you'll understand your options.

Let's go straight to __1.0 Running your first container__.
We'll start with something like what they do there HERE.
Why a little different?
More bang for our learning buck!

## An Initial Inspection Of My Containers

Let's see what I have running on my machine, or just hanging around, Docker image / container wise.

```shell
thom@thom-PT5610:~$ sudo docker ps
CONTAINER ID   IMAGE     COMMAND     CREATED         STATUS         PORTS     NAMES
a7e04ceeb601   alpine    "/bin/sh"   4 seconds ago   Up 3 seconds             happy_clarke
thom@thom-PT5610:~$  sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND                  CREATED              STATUS                      PORTS     NAMES
a7e04ceeb601   alpine    "/bin/sh"                23 seconds ago       Up 22 seconds                         happy_clarke
ab15f727d4fd   alpine    "sh"                     About a minute ago   Exited (0) 49 seconds ago             elated_ramanujan
1319ffbc83a1   alpine    "/bin/sh"                3 minutes ago        Exited (0) 2 minutes ago              elastic_matsumoto
b3124bed7253   alpine    "/bin/sh"                4 minutes ago        Exited (0) 4 minutes ago              flamboyant_bardeen
da18c02f216d   alpine    "echo 'hello Thom fr…"   16 minutes ago       Exited (0) 16 minutes ago             suspicious_bohr
a5c87c722d71   alpine    "ls -l"                  18 minutes ago       Exited (0) 18 minutes ago             gallant_lamarr
181801c99e0d   alpine    "ls -a"                  18 minutes ago       Exited (0) 18 minutes ago             vibrant_grothendieck
b999db463431   alpine    "ls -1"                  18 minutes ago       Exited (0) 18 minutes ago             epic_moore
```

## Big Docker Cleanup

Ah!
I have the alpine image from the Docker Lab Beginner tutorial hanging around.
I am in the mood to cleanup.
Let's do something drastic!

```shell
thom@thom-PT5610:~$  sudo docker system prune -a
[sudo] password for thom:          
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all images without at least one container associated to them
  - all build cache

Are you sure you want to continue? [y/N] y
```

And then a report of many deleted containers followed.
What do I have left?

```shell
thom@thom-PT5610:~$  sudo docker ps
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thom@thom-PT5610:~$  sudo docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
thom@thom-PT5610:~$  sudo docker images
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
thom@thom-PT5610:~$ 
```

Nothing?
Thom!
Why did you do that?
Right now, it's no big deal, AND I want my terminal copies to be clean for you.
BUT, IF I am CAREFUL, moving forward in my journey to Docker Meistery, it should always be easy to relaunch things.
Also, I have development machines at my house, and production machines too.
This is my development machine.
I doubt that once I have personal production containers running that I'd do that.
However, I think I'd rather run MOST of those production containers on a cloud service like [Digital Ocean](https://www.digitalocean.com/) or such.

## An Ubuntu Container

Let's next go to our [Docker Hub](https://hub.docker.com/) accounts on the web.
Don't have one?
Create one!
It's FREE!
If your into any kind of development, and, YES, I am speaking to my data science friends, you want a Docker Hub account.
Would you dream of NOT having a DagsHub account?
Would you dream of NOT having a GitHub account?
Heck! Would you dream of NOT having a Gmail account?
Seriously Thom? Yes - seriously - have a Docker Hub account.
Just sayin.

![Thom's Docker Hub Page](Thoms_Docker_Hub.png)

WHAT?!?!
Thom, you only have one Docker Container on your Docker Hub?
Yep.
I am still pretty new in my late use of Docker.
I used it in a lot of learning and development work around 5 to 6 years ago.
That one repo is for my [CodeWithMosh](https://codewithmosh.com/courses) Docker course that I started on YouTube and then bought.
I hope to upload many more images as I continue this journey.

Let's click on the explore tab up top.
This will take us to a group of options.

![Docker Hub Explore](Docker_Hub_Explore.png)

Well shoot!
There's the lite weight and VERY popular Linux OS image - Alpine near the top.
I encourage you to follow the use of that image using the __Beginner Docker Lab__ mentioned previously.
Scroll down a bit until you see the image for Ubuntu.

![Ubuntu Image Option of Explore](Ubuntu_Option_of_Explore.png)

Click on the Ubuntu image block.
It will take you to a new page.
Look to your right and use the constructively lazy method of copying the `docker pull ubuntu` command.

![docker pull ubuntu](docker_pull_ubuntu.png)

Now, open a terminal and copy that command in there and hit return.
Oops!
You're on Linux?
Add sudo to the front of that.
`sudo docker pull ubuntu`.
What might your output look like?
It might look like this ONCE it has finished downloading.
There's a dynamic element to it.

```shell
thom@thom-PT5610:~$ sudo docker pull ubuntu
[sudo] password for thom:          
Using default tag: latest
latest: Pulling from library/ubuntu
125a6e411906: Pull complete 
Digest: sha256:26c68657ccce2cb0a31b330cb0be2b5e108d467f641c62e13ab40cbec258c68d
Status: Downloaded newer image for ubuntu:latest
docker.io/library/ubuntu:latest
thom@thom-PT5610:~/DagsHub_Repos/Docker_Mastery/My_Docker_Notes/Docker_Mastery$ 
```

Wait!
Where did that go?
It magically goes into the Docker eco system on our machine.
WOW!
I want to dive into such details more in future lessons, but it's nice that Docker just manages this stuff for us.
Let's at least see what our Docker system on our computer tells us about it.

```shell
thom@thom-PT5610:~$ sudo docker images
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       latest    d2e4e1f51132   4 weeks ago   77.8MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Mastery/My_Docker_Notes/Docker_Mastery$
```

Nice! 
We got it. 
It's on our system as an image.
To use it, we run it in a Docker container.

`sudo docker run -it ubuntu /bin/sh`

```shell
thom@thom-PT5610:~$ sudo docker run -it ubuntu /bin/sh
# 
```

What?
Serious?
Yes!
Ubuntu is running in a container accessed through a terminal on our computer system.
That `#` mark is a terminal prompt to our Ubuntu container.
Serendipity!
Thom, why are you making a big deal about this?
Imagine that we want to explore using Ubuntu, but our current OS is NOT Ubuntu.
You could install a virtual machine for Ubuntu.
For that, you'd first need a hypervisor, like VirtualBox or VMWare.
Then you'd need to:
1. download an iso image for Ubuntu,
1. create a new virtual machine in your hypervisor,
1. install Ubuntu on your new virtual machine.

All of that will take __MUCH MORE__ time and __MUCH MORE__ of your machine resources that what we just did.
OK. 
I hope you get it now.
This is a big deal what we just did.

Let's use a our new machine a bit.

```shell
# ls -l
total 48
lrwxrwxrwx   1 root root    7 Apr 28 12:01 bin -> usr/bin
drwxr-xr-x   2 root root 4096 Apr 18 10:28 boot
drwxr-xr-x   5 root root  360 May 31 15:21 dev
drwxr-xr-x   1 root root 4096 May 31 15:21 etc
drwxr-xr-x   2 root root 4096 Apr 18 10:28 home
lrwxrwxrwx   1 root root    7 Apr 28 12:01 lib -> usr/lib
lrwxrwxrwx   1 root root    9 Apr 28 12:01 lib32 -> usr/lib32
lrwxrwxrwx   1 root root    9 Apr 28 12:01 lib64 -> usr/lib64
lrwxrwxrwx   1 root root   10 Apr 28 12:01 libx32 -> usr/libx32
drwxr-xr-x   2 root root 4096 Apr 28 12:01 media
drwxr-xr-x   2 root root 4096 Apr 28 12:01 mnt
drwxr-xr-x   2 root root 4096 Apr 28 12:01 opt
dr-xr-xr-x 760 root root    0 May 31 15:21 proc
drwx------   2 root root 4096 Apr 28 12:04 root
drwxr-xr-x   5 root root 4096 Apr 28 12:04 run
lrwxrwxrwx   1 root root    8 Apr 28 12:01 sbin -> usr/sbin
drwxr-xr-x   2 root root 4096 Apr 28 12:01 srv
dr-xr-xr-x  13 root root    0 May 31 15:21 sys
drwxrwxrwt   2 root root 4096 Apr 28 12:04 tmp
drwxr-xr-x  14 root root 4096 Apr 28 12:01 usr
drwxr-xr-x  11 root root 4096 Apr 28 12:04 var
#
```

THAT is TOO COOL!
We are running a LITE WEIGHT Ubuntu container on our system.
AND it took VERY little time to pull it from Docker Hub and run it.
Can you imagine the possibilities from here?
More coming soon.

WAIT!
How do we exit that gracefully?
Type exit at the Ubuntu prompt.

```shell
# exit
thom@thom-PT5610:~/DagsHub_Repos/Docker_Mastery/My_Docker_Notes/Docker_Mastery$
```

Boom. 
We are back to the local system level of our terminal.
Let's see what we have image wise after exiting.

```shell
thom@thom-PT5610:~$ sudo docker images
[sudo] password for thom:          
REPOSITORY   TAG       IMAGE ID       CREATED       SIZE
ubuntu       latest    d2e4e1f51132   4 weeks ago   77.8MB
thom@thom-PT5610:~/DagsHub_Repos/Docker_Mastery/My_Docker_Notes/Docker_Mastery$
```

Are you seeing what I am seeing?
We have an Ubuntu image stored in our system's docker eco-system.
It's only using up 77.8 MB!
It took a ton less time than creating an Ubuntu virtual machine.
"Well now Thom, that's not fair.
There's no GUI and this is not a full blown Ubuntu machine".
True. True. But that's not what we want when we build Docker environments.
More coming soon.

# Summary

In very few lines of code, we pulled an Ubuntu image from the Docker Hub and launched that image into a container that ran an operational Ubuntu system.
The image itself is stored on our computer and can be launched anytime we wish with a simple `docker run` command.
See this as a foundation to more work.
I hope you also play with the Alpine image.
It's a VERY popular Linux OS for Docker type developments.
You can follow along with the Beginner Lab that was referenced previously.
