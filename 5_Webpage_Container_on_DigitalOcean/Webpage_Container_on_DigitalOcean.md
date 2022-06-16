# Webpage From A Docker Container Running On A Digital Ocean Virtual Machine

> DigitalOcean calls their Virtual Machines Droplets

## Introduction And Background

![Docker Logo](Docker_Logo.png)

We now want to take the next step from the last lesson.
The last lesson covered how to serve a static website from a Docker container.
This next step is a very real world operational step.
We want to launch that same website container on a production level cloud platform - DigitalOcean.

Digital Ocean is like AWS, Azure, and GCP in principle, but it is more simple than all of those.
I like to say that it's more elegant - beautiful and powerful - with just what we need.
While Digital Ocean is powerful, it's more of a "bring your own tools and approaches" kind of cloud platform.
They aren't trying to invent a bunch of new tools that "code it myself" practitioners don't really want or need.
And they are beginner friendly.

I am NOT trying to say that the other cloud platforms aren't good in their own ways.
I am only trying to stress how Digital Ocean is different and advantageous.
Use what you most like and hopefully you can give all of them a fair try.

Find this and all the other lessons of this Docker Mastery journey in my [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery) repo on [DagsHub](https://dagshub.com/).
DagsHub is the Cloud Git Repo system for data scientists and machine learning engineers.
And just so you know, you can get a free DagsHub account.

In the previous lesson, we looked at my repo [Docker Served Static Website](https://dagshub.com/ThomIves/Docker_Mastery/src/master/4_Docker_Served_Static_Website) in my [DagsHub](https://dagshub.com/) repo for [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery).
We went over lesson 2.0 of the Beginner Lab for Docker on the Docker docs website.
I hope you will look through the earlier lessons for this __Docker Mastery Journey__ if you feel like you are missing something in this lesson.

In this lesson, we will learn how to launch that same container from a Digital Ocean virtual machine called a droplet.
This is __ONLY__ a conceptual level lesson to help with this learning step.
There's still more ground to cover for:

* establishing a domain name for the page,
* establishing greater security,
* making the page dynamic,
* adding a backend,
* and adding a lot more standard website functionality,
* creating an API,
* building a test platform,
* adding secure logins for users,
* and many more things to make a complete functional website or SaaS.

This lesson is to show how to serve a simple website from a Docker container running in a virtual machine on DigitalOcean.


## The High Level Procedure

Some of you, who have never done this, may only need the high level procedure.
This would be due to your overall experience with such things.
Even if you need every detail, this high level procedure will help you.
The high level steps of our procedure will also serve as the approximate or exact titles for each section that covers the procedural steps in detail.

Here are the high level procedural steps that we will follow.
1. Create a free DigitalOcean account.
1. Create a new project within your DigitalOcean account.
1. Create a droplet (virtual machine) within your DigitalOcean account.
1. Establish a secure shell connection between our local machine and our DigitalOcean droplet.
1. Use the command line of our droplet from our local machine.
1. Install the Docker engine and Docker Compose on our droplet.
1. Setup SFTP between our local machine and our droplet to transfer files from our local machine to the droplet file system.
1. SFTP our Dockerfile and our HTML file to our droplet.
1. Build our Docker image to create a Docker container on our Droplet.
1. Run the Docker container in detached mode on the droplet.
1. Check to see that we can access our simple static website that is running in a Docker container on our DigitalOcean droplet.

You may come across some other great tutorials that go about things a little bit differently.
Those procedures are OK.
All the procedures are roughly accomplishing the same things, but they may be using different tools to accomplish the same steps.
However, I must confess that I could not find a procedure like the one that I have presented in the previous paragraph.
I was striving to do the above steps, or something close to them, in the simplest possible way.

One video that I found was very thorough and VERY close to what I am showing.
I will include a link to that YouTube video at the end of this document from the Faraday Academy channel.
The main difference was that NGINX was not included in the Docker container.
I hope you will subscribe to Gwen, the owner of the Faraday Academy.
She's a very thorough teacher.

There's also a SaaS instructor that is an AWS champion and a Docker master that I encourage you to consider adding to your group of teachers for this type of material.
His name is Nick Janetakis. 
He teaches you how to build a SaaS app, and he uses Docker heavily.
You can find him on the web AND on Udemy.

Why is my procedure the way that it is?
Two things.
First, I REALLY like to find the simplest way to do something.
Then, after I see how to do that, I am eager to add helpful sophistication.
Second, I am now beginning to realize that I am a bit old school.
I like the simple low level tools that have been around a long time.
And trust me, there are steps that I take, that true computational elders would snicker at.
The main thing I want to encourage you to do is to see my procedure conceptually.
Then, over time, change this procedure to use step descriptions and tools that you prefer.

Finally, I worked through all the above steps over many days.
I made many mistakes along the way.
Many of them were basic conceptual mistakes that made me laugh at myself and sometimes cringe in embarrassment.
I admit to such things so that if you encounter similar learning hurdles, you won't feel alone.
It still amazes me how, when I am trying something completely new, I can forget basic principles that I already knew.
However, once I get over the pain of lost time and embarrassment with myself, I am grateful to be more skilled for the future.

## Create A Free DigitalOcean Account

Go to [DigitalOcean](https://www.digitalocean.com/) to sign-up for your free account if you do not already have one.
I will forgo going through the details on how to sign up for DigitalOcean.
A good web search on how to sign-up for DigitalOcean will guide you well, but even the sign-up process itself will guide you.
This page in DigitalOcean Docs, [Getting Started with DigitalOcean](https://docs.digitalocean.com/products/getting-started/), has a Sign Up section and more.

## Create A New Project Within Your DigitalOcean Account

So that you can manage resources in logical groups, it's good to create projects by name.
When you log into Digital Ocean, you are taken to your DigitalOcean control panel.
In the upper left, you will see where you can create a new project.
The below image is a screen shot of my control panel.
Just follow the indicated steps and describe things clearly.
When DigitalOcean makes suggestions based on the nature of your project, just be happy to be exposed to them.
You needn't feel compelled to explore and use everything right away.

![Create New Project Screen](2_Create_New_Project.png)

Great. 
Now we have a project to assign resources to.
Note that I will be using my existing project indicated by a partial name in the upper left.
It's full name is __Simple-Dockerized-WebSite__.

## Create A Droplet (Virtual Machine) Within Your DigitalOcean Account

There are many ways to use DigitalOcean and many ways to go about each kind of work you can do on DigitalOcean.
For each type of task, you will still be using a virtual machine (a droplet) or a cluster of virtual machines.
Those clusters of droplets would be managed by Kubernetes.
DigitalOcean is now offering some high level simplified work paths.
They are definitely worth checking out.
I am not discouraging the use of those higher level work paths.
However, for myself, I feel that once I start using tools that do many of the background steps for me, I can lose some of my low level skills.
Those low level skills are great and can help you be more creative and agilent when necessary.
So, I am only saying, be careful to learn and maintain some low level skills even as you adopt high level tools.

That said, creating a virtual machine, on any given cloud platform, is something that we all want to know how to do.
Keeping with their __Ocean__ theme, it's not surprising that DigitalOcean would call their virtual machines __droplets__.
Let's create a virtual machine, a droplet, in our DigitalOcean account.
You can use the __Create__ button in the upper right OR the __Droplets__ option under __Manage__ in the left menu.
Either way, we want to create a droplet.
So that we are sure to be looking at the same screen, choose the __Droplets__ option under __Manage__ in the left menu.
You will first see a screen like the one below.

![Choose Droplet](3_DO_Control_Panel_Droplet_Focus.png)

Once you click on _Droplets__ you will see the next screen.

![Create Droplet](3_Create_Droplet_Screen.png)

Now simply click on the __Create Droplet__ button.
The screen below will appear at the top of the page.
It really does not matter what parameters that you choose for your virtual machine.
However, I will encourage you to choose the ones that I have chosen.
I've chosen the simplest and least expensive ones, and they are more than adequate for our needs.

![Choose Type Of Droplet](3_First_Droplet_Choices.png)

Scroll the page down until you see the options shown in the below image.
Choose a number that's not grayed under a location nearest to you.
Hence, since I live in Southwest Idaho USA, I picked San Francisco 3.

![Choose Droplet Location](3_Second_Droplet_Choices.png)

Scroll down to the next section shown in the next image.
If you already have an SSH key for your local machine, use that and give the key a name.
If you use multiple machines, you'll just want to add an SSH key for each machine that you will use to work with DigitalOcean.
IF you have never used SSH keys, I encourage you to take the time right now to learn how to create them and use them.
It's easy on Linux and MacOS.
It's been a while since I created one for Windows, but I don't remember it being hard.
When you search for creating SSH keys, search with __creating SSH keys on <your OS>__.

The high level procedure is:

1. Create your ssh keys - public and private
1. Know where your public and private keys are on your system (they will be in the same directory)
1. ONLY share your public key with places like GitHub, DigitalOcean, etc.
1. ONLY share your private key file location with programs on your machine (we will do this later with FileZilla)

Also, when you add an SSH key for a machine, you can usually give it a descriptive name.
It's good to do this so that you can remove old keys for old machines that aren't in use anymore.

Remember, this is a simple website and simple example that we intend to serve.
I recommend for this exercise to keep the remaining checkboxes in the below steps of the below image blank.

![More Droplet Configuration Choices](3_Third_Droplet_Choices.png)

The final part of the droplet setup screen is shown in the below image.
We only need one droplet.
I've named mine a super long descriptive name.
How you name is totally up to you.
__Note__ that you cannot use underscores in the name.
You can add a tag name as suggested too.
I only have one project in my DigitalOcean control panel so far.
If you have multiple projects, choose which project you want this droplet to belong to.
Finally, create your droplet.

![Name and Create Droplet](3_Fourth_Droplet_Choices.png)

## Establish A Secure Shell Connection Between Our Local Machine And Our DigitalOcean Droplet

If you hover your mouse pointer over the IP address of your virtual machine, the blue __Copy__ text will appear to the right of the IP address.
Click the __Copy__, and the IP address is now in your keyboard buffer (clipboard).

![Find IP Of Created Droplet](4_IP_Of_Created_Droplet.png)

Open a command terminal on your machine.
Type `ssh root@<ip_address>`.
For my specific case, that would be `ssh root@164.92.120.60`.
The below terminal interactions show my first connection to this new droplet through a secure shell connection.

```shell
thom@thom-PT5610:~$ ssh root@164.92.120.60
The authenticity of host '164.92.120.60 (164.92.120.60)' can't be established.
ECDSA key fingerprint is SHA256:Z5g/hkOGwDeh9/sKQjI82xPAtzlT883djguipqauvrk.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '164.92.120.60' (ECDSA) to the list of known hosts.
Welcome to Ubuntu 20.04.4 LTS (GNU/Linux 5.4.0-107-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Mon Jun 13 22:54:40 UTC 2022

  System load:  0.0               Users logged in:       0
  Usage of /:   6.3% of 24.06GB   IPv4 address for eth0: 164.92.120.60
  Memory usage: 20%               IPv4 address for eth0: 10.48.0.5
  Swap usage:   0%                IPv4 address for eth1: 10.124.0.2
  Processes:    103

71 updates can be applied immediately.
45 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable



The programs included with the Ubuntu system are free software;
the exact distribution terms for each program are described in the
individual files in /usr/share/doc/*/copyright.

Ubuntu comes with ABSOLUTELY NO WARRANTY, to the extent permitted by
applicable law.

root@ubuntu-droplet-1-simple-static-website-thru-docker:~#
```

Understand that you are literally now connected to your droplet with a command line interface.
It is totally appropriate to get up and dance now ... even if someone is watching ;-) .
But wait!
There's yet another way to connect via a command line console to your droplet.
Refer to the previous image again. 
The name of the your droplet in blue is a link to a page that provides many extra bits of information and options for your droplet.
This page for my droplet is shown below.
Note that in the top right area is a blue link called __console__.

![Console From DigitalOcean Page for Droplet](4_Console_From_DigitalOcean.png)

Click that link, and you will see a console startup on your machine.
My version of that console on my machine looks like the following.

![Console Started From DO Droplet Page](4_Console_Started_From_DO_Droplet_Page.png)

You can use either method:

* a terminal on your machine ssh connected to your droplet,
* or the console provided by your DigitalOcean droplet control panel.

The important thing is that now we have command line access to our droplet.
Now we can manage that droplet like we would want to manage any of our other linux machines - virtual or real.

## Use The Command Line Of Our Droplet From Our Local Machine

I suggest that you run some linux command line commands on your droplet to see that you are in fact interacting with a Linux Ubuntu distribution.
We will be using that command line quite a bit in the next session.
There are some additional slick things that you can do to improve the look and feel of working with this droplet.
We will cover those in future lessons.

## Install The Docker Engine (And Docker Compose) On Our Droplet

For the command line commands in this section, we will __not__ show the output lines of the terminal except for the last command.
That command is a great way to verify our install.
I want to provide THAT output so that you can detect if anything went wrong with your Docker installation.

Let's run these next two commands on our droplet as good stewards of it.

`sudo apt-get update`

`sudo apt-get upgrade`

The next group of commands prepare our droplet for our Docker engine installation.
Please see the learning step [Docker Concepts and Install](https://dagshub.com/ThomIves/Docker_Mastery/src/master/0_Docker_Concepts_and_Install) to understand the details of the install steps.

`sudo apt-get install ca-certificates`

`sudo apt-get install curl`

`sudo apt-get install gnupg`

`sudo apt-get install lsb-release`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

```shell
echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) stable nightly test" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

Finally, we do an update for the new packages installed.

`sudo apt-get update`


This next line actually installs the Docker programs that we need to run the Docker engine.

`sudo apt-get install docker-ce docker-ce-cli containerd.io`

The next command line command tries to run the hello-world image to launch it in a container.
It is not yet on our droplet, so Docker will then pull that image / container from Docker Hub, and then run it.

`sudo docker run hello-world`

The output on my Linux box for this command is shown below.

```shell
root@ubuntu-droplet-1-simple-static-website-thru-docker:~# sudo docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete 
Digest: sha256:80f31da1ac7b312ba29d65080fddf797dd76acfb870e677f390d5acba9741b17
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/

root@ubuntu-droplet-1-simple-static-website-thru-docker:~#
```

Docker compose is not yet installed.
We do not need it for this step, but we will use it in the future.
If you want to install it for the experience of it, the commands are below.
Again, please see the learning step [Docker Concepts and Install](https://dagshub.com/ThomIves/Docker_Mastery/src/master/0_Docker_Concepts_and_Install) to understand the details of the install steps.
I also like [this tutorial by "did code"](https://didcoding.com/tutorial/setting-up-a-droplet-and-installing-docker/) for explanations.

Obtain Docker Compose, install it, and set it up.

`sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`

Make sure it is executable. 

`sudo chmod +x /usr/local/bin/docker-compose`

Some people like to create this symbolic link. 
You can determine if you need or want this.

`sudo ln -s /usr/local/bin/docker-compose /usr/bin/docker-compose`

A good way to check your Docker Compose install is to check the version from the command line with the following command.

`docker-compose --version`

You will see something similar to the following output if all is good.

`docker-compose version 1.29.2, build 5becea4c`

## Setup SFTP Between Our Local Machine And Our Droplet

We do this to transfer files from our local machine and the droplet machine's file system as necessary.
__FileZilla__ is a great tool for doing this with secure shell FTP (secure shell file transfer protocol - SFTP).
I recommend installing it from your Linux Distro's software management application.
You can install __FileZilla__, or something like it, on Windows and Mac also.
I used this guide on Docker Docs, [How to Transfer Files to Droplets With __FileZilla__](https://docs.digitalocean.com/products/droplets/how-to/transfer-files/), to install __FileZilla__ and begin to use it.
Remember, when you are telling __FileZilla__ where to find your __private ssh key file__, you are telling a program installed on your machine that is controlled by your security where to find your private key, so that your machine can connect with machines (such as droplets on DigitalOcean) that have your __public ssh key__.

## SFTP Our Dockerfile And Our HTML File To Our Droplet

After following the steps to install FileZilla, we are ready to transfer our Dockerfile and our HTML file to our droplet.
Hey Thom, why not use vi or vim or nano to author those files from your droplet console?
Yeah right! I am too lazy for that.
Plus, I wanted to a tool in place that I could use to move large files and large numbers of files from my local machine to my droplets.

Per the FileZilla install directions, my setup for my droplet's IP looks like the following.

![FileZilla Setup For SFTP To Droplet](6_A_FileZilla_Setup.png)

The first that you connect with SFTP, you will see this warning from FileZilla.
FileZilla is just making sure that you want to connect using your ssh to this ip address.
And now that we've verified that the ip address is the correct one, we can trust the key and add this ip address to our ssh cache.

![FileZilla First Connection Warning on SSH Connection](6_B_FileZilla_That_Is_OK.png)

Next, let's use some additional power of FileZilla and create a new directory for our Dockerfile and our HTML file.

![FileZilla Create /home/website Directory](6_C_FileZilla_Create_home_website_dir.png)

Nice!
Now we can highlight our Dockerfile and Hello_Docker.html file to our new directory on the droplet.

![FileZilla Successful Move Of Files To Droplet](6_D_Copy_Dockerfile_HTML_to_Droplet.png)

FileZilla shows that the move was successful. 
Let's also `cd` into /home/website in the droplet console and verify that our new files are there.

![Console View of SFTP'd Dockerfile And Hello_Docker.html File](6_E_Seeing_Dockerfile_HTML_In_Droplet_Console.png)

SWEET! 
Now we can build our Docker image and create our Docker container.

## Build Our Docker Image From Our Dockerfile To Create A Docker Container On Our Droplet

Now that we are in the directory where our Dockerfile and our Hello_Docker.html file resides, we can run the following command in our droplet console.

`docker build -t website:0.1 .`

This command will yield results for you similar to those shown in my console for my droplet.

![Docker Image Build Results](7_Docker_Build.png)

Oh My!
This is getting serious!
We are almost there :-) .

Let's check Docker processes and Docker images.

![Docker Processes And Images Check](7_Docker_PS_And_Images_Check.png)

We should expect just this.
We've only built our image so far.
It is not yet running.
So we see the website image and the hello-world image that we ran and that exited earlier after installing Docker, but no processes (containers) are currently running.

## Run The Docker Container In Detached Mode On The Droplet

Now that we have a built image, we can run the image in Docker container using ...

`docker run -p 80:80 -d -P website:0.1`

This command will give you output similar to what is shown in my droplet console.

![Results Of Docker Run](8_Docker_Run.png)

__Note__ that we have a big return id for our container.
Well, the container for our website is running and its port 80 is exposed to port 80 of our droplet.
We should be able to see our website being served from http://164.92.120.60/.
I hope I did not just should on us!

## Check Our Website's Accessibility

Oh my!
It actually worked!
Wooo Hoooo!
But alas, it's only on the __Dark Web__.

![Our Simple Website Served Up To The World](9_It_Is_Alive.png)

# Some Other materials That Seemed Good To Me

I think Gwen of the Faraday Academy on YouTube is doing a great job educating and helping people in this space.
If you want to see an alternative approach, check out her two videos below.

[Deploying a Web App with Docker & Github Actions | Part 1](https://www.youtube.com/watch?v=JsOoUrII3EY)

[Deploying a Web App to Digital Ocean with Docker & Nginx | Part 2](https://www.youtube.com/watch?v=hf8wUUrGCgU)


I also found the __Did Coding__ channel to be helpful.
Their [Setting up a Digital Ocean Droplet With Docker](https://www.youtube.com/watch?v=dGBjBECs6m0) video was helpful.
And their website has [The Same Material But In Website Tutorial Form](https://didcoding.com/tutorial/setting-up-a-droplet-and-installing-docker/).

# Summary

That was WAY MORE FUN than we should be allowed to have!
But we had it anyway.
You should be dancing - yeah!
Next step?
Let' grow the abilities of our Dockerized website in the wild.
There's still tons of things that we can do better, BUT we've learned the basics, and now we can grow a lot from here.


