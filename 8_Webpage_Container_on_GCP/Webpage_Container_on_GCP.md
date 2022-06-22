# Docker Container Website Running On Google Cloud


## Introduction And Background


![Docker Logo](Docker_Logo.png)


Find this and all the other lessons of this Docker Mastery journey in my [Docker Mastery](https://dagshub.com/ThomIves/Docker_Mastery) repo on [DagsHub](https://dagshub.com/).
DagsHub is the Cloud Git Repo system for data scientists and machine learning engineers.
And just so you know, you can get a free DagsHub account.
I hope you will look through the earlier lessons for this __Docker Mastery Journey__ if you feel like you are missing something in this lesson.
The next step following from the last three lessons is to do the same thing we did in those lessons in Azure, AWS, and DigitalOcean cloud services.

I was REALLY curious about this step of the journey.
I've grown to not only appreciate the way that Google develops their tools for the world, but to admire and emulate their approaches too.
If Google people are reading, especially developers of the Google Cloud Platform, I give you a big thumbs up!
The last three lessons have covered how to serve a static website from a Docker container running in virtual machines on DigitalOcean, AWS, and Azure.
The exercises on DigitalOcean and AWS went pretty smoothly.
The work in Azure was OK. 
Microsoft provides a ton of security due to who they serve and how they serve them, so it can be more challenging at times to use.

I found GCP to be AMAZINGLY elegant!
Especially the console that they provide.
AND who could be surprised?
Their console is running in a Chrome instance.
I still have a slight preference for DigitalOcean, BUT DANG! 
Google Cloud Platform, GCP, I love you!
I get the sense that AWS is more popular than GCP ... Why?
I don't mean this as a slight to AWS as much as I mean it as a "Hat off" to GCP.


As in the previous three lessons, in this lesson, we are only learning how to launch the same container we've been launching from a virtual machine.
This time, we are doing that in GCP.
As I've stated in the previous three lessons, this is __ONLY__ a conceptual level lesson to help with this learning step.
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


## The High Level Procedure


This section is a repeat from the previous three lessons.
If you've got it, move on for time sake.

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


There's other important information at this point that I covered in the previous three lessons.
I will ask you to review those lessons to get that information.
However, one paragraph bears repeating here.
Why is my procedure the way that it is?
Two things.
First, I REALLY like to find the simplest way to do something.
Then, after I see how to do that, I am eager to add helpful sophistication.
Second, I am now beginning to realize that I am a bit old school.
I like the simple low level tools that have been around a long time.
And trust me, there are steps that I take, that true computational elders would snicker at.
The main thing I want to encourage you to do is to see my procedure conceptually.
Then, over time, change this procedure to use step descriptions and tools that you prefer.

## Setting Up Your GCP Account

Have you noticed that you can "Use Google" to log onto many MANY other sites' services?
Guess what! 
If you're in Chrome, and you're logged into Google, when you go to GCP, it knows you!
Just saying. 
Kinda spooky and cool at the same time.
We want to choose "Create a VM".

![Google Cloud Platform Home](00_GCP_Home.png)

During this process, GCP wanted me to setup my billing.
Google already has access to my payments information, since I use it to buy things online, so it was easy to complete.
The result is shown next.

![Billing](01_Billing.png)

## Setting Up Your Virtual Machine

Next, GCP wanted me to enable their "Compute Engine API".
Sounds good. 
I did so.

![Enable The Compute Engine API](02_Compute_Engine_API.png)

You'll see a status of the "Compute Engine API" being setup as shown next.

![The Compute API Being Enabled](03_Compute_API_Build.png)

Once the "Compute Engine API" is setup, you are taken to "Create an instance" for specifying the VM parameters that you want.
The one shown below, were the starter parameters that GCP suggests. 
This is a good general purpose VM.
I am CHEAP, so I went hunting for the minimal.
We don't need much for our simple exercise.

![The Initially Suggested Virtual Machine](04-0_VM_Define.png)

I landed on the series and machine type shown below.
Only $0.01 per hour!
I encourage you to explore through each field for educational and awareness purposes.

![Finding A Cheaper Virtual Machine By Machine Type](04-1_VM_Define.png)

The next image shows the next pieces of information needed.
At this post I was keeping it simple and choosing acceptable defaults or NOT accepting and enabling additional services.
Check out the GPUs! 
Pricey!
But they are on the other platforms too.
I hope to do a study of which platform provides the most economical hard core training clusters.

![Virtual Machine Setup Scrolled Lower](04-2_VM_Define.png)

The next screen shows the final options for instance creation, and has an important field Firewall section.
We DO WANT to allow HTTP and HTTPS traffic.
Then we create this VM instance.

![Virtual Machine Setup Page Bottom / Create](04-3_VM_Define.png)

Why am I showing the "gcloud command line"?
I don't know. I do not know.
At the time, I was hunting around and thought it might be important or extremely useful.
I have not yet learned to use it, but it looks cool and as though you could store it to rapidly recreate an identical instance in the future.

![The GCloud Command Line](05_gcloud_command_line.png)

During create, I got the following screen.
Darn! 
This was supposed to be easy! 
Notice how it says, "Please try again." ?
I didn't do that, and I immediately went to research it.
I found nothing useful.
I did send feedback
Then I thought, I will at least try to turn off the firewall stuff - mistake on my part!
Thom! When the message says, "Please try again", why can't you just try that first?
Because I am still that anal.
Next time at least, I will know better.
You'll see that later, having those Firewall choices for HTTP(S) Traffic was important.

![Virtual Machine Creation Failure](06_Create_Fail_1.png)

When I did retry, I received this next intermediate screen.

![VM Creation Success](07_Create_Middle_Msg.png)

I clicked "CREATE INSTANCE" and received, after a reasonable amount of build time, the next screen.
Success! 
For now.

__NOTE__ the little area to the right of the instances menu (we only have one instance now) that says "Connect" and has "SSH" under it. 
Clicking that will give you multiple options for how to SSH connect to your VM.
I chose the top one - a console option.

![Virtual Machine Instances Panel](08_VM_Created_VMs_Control_Panel.png)

I just have to say at this point - HURRAY! 
This console ROCKS!
Do you see those up and down arrows in the upper right? 
Those activate file upload and download functions - RIGHT FROM THIS CONSOLE!
We don't even need FileZilla here. 
We really shouldn't be surprised here.
This is Google's forte after all.
Also, I still used FileZilla for consistency with our general procedure.
But I wanted you to be aware that with GCP, you don't need an SFTP application like FileZilla.
Do take the time to explore the features of this Console to your GCP VM.
It is the best platform provided console by far.
DigitalOcean's was good.
AWS's was - eh ...
Azure's was ... well it wasn't - Azure tells you how to use your terminal on your local machine to access your VM.

![The SSH GCP Console - BEST Cloud VM Console By Far](09_SSH_Open_In_Browser_Window.png)

I was curious too how the GCP Console automagically setup the SSH between my computer and the VM.
I am not sure what it did, but I think it was really just between my Google account and my VM and through this Chrome based console.
However, I went looking through the control panel for my VM.
How did I get there?
In your list of VMs, and we only have one so far, you can click on the instance name to go into the control panel for that VM.
The one for my instance-1 is shown next.
I encourage you to open it and look around. 
It's rich.

![The Virtual Machine Control Panel](10_VM_Control_Panel.png)

I scrolled to the area where the SSH keys are located.
The two keys shown were automagically generated by GCP.
The second key was exactly like my main public key on my machine for the first MANY characters, so I thought it had harvested that key on it's own. 
No. It didn't, but I was sure fooled.
I later added my public SSH key to this list, so that I could do other operations between my local machine and my VM.
Also notice my username - thom_ives.
This was also automagically generated and does NOT match the username default associated to my public key.
More on this later.

![Automatically Created SSH Keys](11_SSH_Keys_Found.png)

## Transferring Our Files To Our GCP VM Using SFTP

Now to setup FileZilla, even though we don't have to, but we will for consistency with the other lessons.
The information needed to SFTP to my new virtual machine is shown next. 
__NOTE__ that the IP address was copied from the VM instances menu where it's called the "External IP".
When you "mouse hover" over it, a copy icon will appear for you.
I also had to use "thom_ives" for the username, but there's another option.

![FileZilla Setup For GCP Virtual Machine](12_SFTP_Setup.png)

At this point, I found that I could not connect!
Why?
Those two SSH keys had nothing to do with my local machine.
A more careful inspection finally showed me that I had fooled myself into thinking that GCP had reached into my local machine and had collected my public SSH key - it had not!
But DANG! 
The front of the keys was so close.
I had to add my public key to the list of keys.
Note that GCP could discern the username associated with that key. 
Hmmm.

![Add My SSH Public Key](13_SSH_Keys_Add.png)

Armed with this corrected knowledge, I changed the username and was able to connect.

![Correct Username To Align With SSH Key](14_SFTP_Corrected_UserName.png)

The next screen shows me trying to create a new directory for our Dockerfile and webpage file under the `thom_ives` directory.
Denied!
It would NOT let me do that.
Why?
To the GCP VM, I am NOT `thom_ives` right now.
I am thom.
Only `thom_ives` can do such actions under the `thom_ives` directory.
But since you are logged in as `thom`, you can do such things as `thom`.

![Create Directory For Dockerfile And Web Page HTML - DENIED!](15-0_SFTP_New_Dir_thom_ives.png)

Just so you know, I created the `webpage` directory under `thom_ives` using the console as shown below.

```shell
thom_ives@instance-1:~$ mkdir webpage
thom_ives@instance-1:~$ ls
webpage
thom_ives@instance-1:~$ whoami
thom_ives
thom_ives@instance-1:~$
```

The GCP VM did indeed allow me to create directories under `thom` as shown next, because I am logged in as `thom`.

![Create Directory For Dockerfile And Web Page HTML With SSH Username](15-1_SFTP_New_Dir_thom.png)

With the directory created, I, `thom`, then SFTP transferred the Dockerfile and the webpage file to the new directory. Yay!

![Dockerfile and Web Page HTML SFTP'd Successfully](16_SFTP_Dockerfile_HTML_Done.png)

The next image just shows me finally discovering the file upload capabilities of the GCP VM console.

![You Can Use The SSH Console To Upload Files](17_Upload_From_Consol.png)

However, FURTHER exploration of the capabilities of this console showed me that I could even change the login name for this GCP VM. 
Wow! 
Nice!
By the way, I am easily amused and impressed.

![Change Username In SSH Console](18_New_User_Name.png)

## Install The Docker Engine (And Docker Compose) On Our Droplet

This is the same procedure from the previous three lessons, so you can skip it if you've seen those.

Let's run these next two commands on our VM as good stewards of it.

`sudo apt-get update`

`sudo apt-get upgrade`

The next group of commands prepare our droplet for our Docker engine installation.
Please see the learning step [Docker Concepts and Install](https://dagshub.com/ThomIves/Docker_Mastery/src/master/0_Docker_Concepts_and_Install) to understand the details of the install steps.

`sudo apt-get install ca-certificates`

`sudo apt-get install curl`

`sudo apt-get install gnupg`

`sudo apt-get install lsb-release`

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`

In the OTHER three lessons, we always chose an Ubuntu OS for our VMs.
In this one, our image is built on Debian. 
Just so you know, Debian is the base to Ubuntu.
The next line is the one that we've been using.

```shell
echo \
    "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
    $(lsb_release -cs) stable nightly test" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

We only need to change the places that it says `ubuntu` to `debian` as shown next.


```shell
echo     "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian \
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
thom_ives@instance-1:~$ sudo docker run hello-world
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

thom_ives@instance-1:~$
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

## Build Our Docker Image From The Dockerfile

First, ensuring that we are in the directory where our Dockerfile and our Hello_Docker.html file resides, we can run the following command in our VM console.

`docker build -t website:0.1 .`

This command will yield many results in a nice blue color in our console readout that we saw in the previous lessons. 

Now let's check that the image was built and recorded in the VMs Docker Ecosystem. 

```shell
thom@instance-1:~/web_page$ sudo docker images
REPOSITORY    TAG       IMAGE ID       CREATED          SIZE
website       0.1       ded0da597328   18 seconds ago   142MB
hello-world   latest    feb5d9fea6a5   9 months ago     13.3kB
thom@instance-1:~/web_page$
```

## Run Our Image In A Docker Container

Now that we have a built image, we can run the image in Docker container using ...

`sudo docker run -p 80:80 -d -P website:0.1`

This command will give you output similar to what is shown in my droplet console.

thom@instance-1:~/web_page$ sudo docker run -p 80:80 -d -P website:0.1
057b18509e75a14784b44f688e7095d25fb7db16c82e3f5976a513bdcf1ecd16
thom@instance-1:~/web_page$

## Test Access To Our Webpage In Chrome and Firefox

OK, now it's time to test these!
Ugh! They did not work!
Why? 
I had to go back to the firewall settings in this VM's control panel and allow the HTTP traffic.
Even though NGINX is NOT yet setup for HTTPS, I turned that on too for the experience.

![Edit Virtual Machine Firewall To Allow HTTP](19-0_Firewalls_Allow_HTTP.png)

After checking them both, I saved my changes at the bottom of this control panel.
After a short time, the VM was udpated to show that both HTTP and HTTPS traffic was "on".

![Edit Virtual Machine Firewall To Allow HTTPS Also](19-1_Firewalls_Allow_Both.png)

## Testing That The Webpage Serves

The images tell the story.
Make sure you type `http://<your_vm_external_ip_address>` into the URL of your browser(s).

![Works In Chrome](20-0_Chrome_Works.png)

![Works In Firefox](20-1_Firefox_Works.png)

# Summary

This was the LAST cloud platform that I intended to cover.
Would you suggest that we try another one?
What have we learned though?
Our general procedure works across all cloud platforms.
Sure, each cloud platform has slightly different options for setting up our virtual machines.
However, it's the same __GENERAL__ procedure:
1. Setup a virtual machine,
1. Setup SSH to that machine to do command line operations and SFTP operations,
1. Install Docker stuff,
1. Load our Dockerfile and other files,
1. Build our image and run it in a container,
1. Make sure our webpages can serve.

We can do many MANY more things with Docker containers.
The main thing we've seen is that Docker containers run consistently anywhere we install the Docker engine.
What else can we do with Docker containers?
Let's keep hiking together to find out!
