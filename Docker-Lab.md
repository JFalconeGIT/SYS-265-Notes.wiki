# PreLab - Setting up docker01:

We need to set up our docker01 machine with proper configs, such as: 

* IP configuration - 10.0.5.12
* Hostname - docker01-yourname(jayden)

You will need to figure out how to use:
* netplan to configure a static IP address using /etc/netplan/00-installer-config.yaml
* update cloud.cfg to save the new hostname
* update hostname, host file

***

## Configure Ubuntu Cloud Server using netplan: 

`sudo passwd champuser`

`cd /etc/netplan
sudo vi 00-installer-config.yaml`

<img width="936" height="596" alt="image" src="https://github.com/user-attachments/assets/cd136e73-7ade-405e-96bf-ea9d0e6ed38f" />

and use the following command to save and confirm the settings: 

`sudo netplan apply`
 
`ip addr` 

`ip route show`

[Resource](https://gal.vin/posts/2023/ubuntu-static-ip/)

***

## Hostname Configs: 

`cd ~`

`cd /etc/netplan`

`sudo vi /etc/hostname`

* change hostname to docker01-jayden

`sudo vi etc/hosts`

* update the same as netplan

`sudo vi /etc/cloud/cloud.cfg`

* Make sure the line preserve_hostname is set to True. 

<img width="1011" height="65" alt="dummy" src="https://github.com/user-attachments/assets/e25dbbb2-340e-4929-8e38-bcef00ddb277" />

`sudo systemctl reboot`

[Helful Resource](https://phoenixnap.com/kb/ubuntu-20-04-change-hostname)

***

## Named Sudo User: Ubuntu

`sudo adduser jayden`

`sudo usermod -aG adm jayden`

`sudo adduser jayden sudo`

`id jayden`

`su - jayden`

***

## Disable the SSH root login

`sudo vi /etc/ssh/sshd_config`

> * PermitRootLogin - replace yes with no

Save and reset the service - 
`service ssh restart` 
`service ssh start`

***

# Don't forget to add docker01 to DNS records

***

## Adding docker01 to realm 

`sudo apt-get install realmd`

`realm discover jayden.local`

* Install all the required packages listed in this output. In my use case, run the following:

`sudo apt-get update`

`sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit`

`sudo realm join jayden.local`

# Deliverable 1 
Screenshot showing a PuTTY or PowerShell SSH session from mgmt01 (use the hostname, not the IP address).  Elevate to root using sudo -i and within the session, ping champlain.edu.

<img width="1306" height="1406" alt="image" src="https://github.com/user-attachments/assets/31ec46d5-fa52-4b3d-9aed-013ba75ee2df" />

***

# Install Docker 

I will be using instructions for steps 1-3. These instructions can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04), and [here](https://docs.docker.com/engine/install/ubuntu/)

# Deliverable 2  
Confirm the Docker Service is running and provide a screenshot.

<img width="1269" height="765" alt="image" src="https://github.com/user-attachments/assets/ee0527fb-947a-4454-9049-e75a74450d8a" />

# Deliverable 3
Could you confirm that your sudo user can access and print version information by taking a screenshot?

<img width="1014" height="996" alt="image" src="https://github.com/user-attachments/assets/d942a983-6a07-4ac6-ba80-e0c15b633285" />

## [Executing the Docker Command Without Sudo](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04#step-2-executing-the-docker-command-without-sudo-optional)

# Deliverable 4
After running the Docker hello world application as your named user & providing a screenshot, could you explain what happened?

<img width="1284" height="980" alt="image" src="https://github.com/user-attachments/assets/34057826-d057-4ecb-895c-cd647e1c891e" />

In the screenshot above, the system can't find the Hello World file locally, so it pulls it from Docker's repository and displays it. This ensures that Docker is working properly through a test.

***

# Install Docker-Compose

The reference for this portion can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-22-04)

# Deliverable 5
Could you provide a screenshot that shows the Docker Compose version?
<img width="1206" height="170" alt="image" src="https://github.com/user-attachments/assets/5a93b222-1c5c-423d-a065-3c6d03addb91" />

***

## Hello SYS-265

The following command pulls down an Arch Linux-based [docker image](https://hub.docker.com/_/archlinux), invokes it in a container, and runs /bin/echo "HELLO SYS-265 SNOWY DAYS" before deleting the container.

# Deliverable 6 
Provide a screenshot showing your "Hello Message":

<img width="1524" height="366" alt="image" src="https://github.com/user-attachments/assets/01ec893e-355a-47b5-9d9c-717d2e89d2c8" />

You can list the downloaded images on docker01 via the following command.

<img width="1458" height="208" alt="image" src="https://github.com/user-attachments/assets/d3a8be1a-2ad9-415b-bdfe-67573b35a771" />

***

# Docker Arch Linux Container 

Using commands, do the following: 

* Print out the current version of Ubuntu

* Print out the current version of the Linux kernel

* Invoke the container of the stored Ubuntu image, as well as an interactive bash command prompt

* Print out the kernel being used by the Ubuntu container 

# Deliverable 7

Provide a screenshot and written answer to the question: Based upon the version of kernels you see displayed within and outside of the container, what do you think is going on?

<img width="2478" height="378" alt="image" src="https://github.com/user-attachments/assets/0a2dab53-46f1-428e-8420-6e7d49584744" />

The kernels are ensuring they are fully compatible with other kernels and versions. 

***

# Docker Web Application 

The following will download the image, application, and dependencies for a simple Python web app. 

<img width="1314" height="506" alt="image" src="https://github.com/user-attachments/assets/f3c7b3c9-0dac-4cd2-b893-0d705aea5418" />

# Research the Docker run command.  What do the -d and -P mean?

These two additions to the command are flags that modify how the container runs and is handled. 

* -d is detached mode, meaning the container runs in the background. The container will start, but the terminal will still be free for other commands. You will only see the container's ID as output, not its internal logs or process activity. 

* -P automatically maps all ports exposed in the Dockerfile to random high-order ports on your host machine. 

***

# Docker Networking 

Run the command `docker ps` and take a look at the output. The output should be similar to my screenshot below. 

<img width="1252" height="79" alt="image" src="https://github.com/user-attachments/assets/70dec2a3-e572-4360-a98e-9c86530ae42d" />

We will call this "PortX."

Docker has configured packet forwarding on the base OS. Traffic destined to host PortX/tcp will be sent to the containerized application listening on 80/tcp. We will also need to allow port 32768 through the firewall since that is the port seen in the screenshot above. 

# Deliverable 9.  Screenshot showing a browsing session between mgmt01 and docker01 on the port shown in docker ps (you may have another port)

<img width="2502" height="972" alt="image" src="https://github.com/user-attachments/assets/501226b8-d15a-4068-bf67-5231a24f147a" />

<img width="2554" height="1512" alt="image" src="https://github.com/user-attachments/assets/3c5bea25-1871-48c7-99dc-3250dc4269ee" />

Could you stop the testapp?

<img width="2554" height="254" alt="image" src="https://github.com/user-attachments/assets/faccd189-1ddf-4507-b0a7-4298c813b596" />

***

# Dockerized WordPress

In this example, we will use a Docker Compose file (docker-compose.yml) to identify the attributes of a WordPress installation, including the operating system, software, and database dependencies. We will use Docker Compose (rather than Docker run) to bring up the container.

Parse instructions on [Quickstart: Compose and WordPress](https://github.com/docker/awesome-compose/tree/master/wordpress-mysql) to create and configure a new WordPress image.

<img width="904" height="561" alt="image" src="https://github.com/user-attachments/assets/21d4fa4a-2601-4145-8e58-c2dca105810f" />

## Start WordPress Container

<img width="228" height="45" alt="image" src="https://github.com/user-attachments/assets/23ee881b-f94d-4652-9aa8-aef0db81c154" />

## Allow Ports through firewall

<img width="446" height="66" alt="image" src="https://github.com/user-attachments/assets/bc062692-93fe-421b-bf1c-420b27b7e898" />

## Access and Edit WordPress

Open a browser and navigate to: http://docker01-yourname:8080.
Could you complete the WordPress installation through the web interface?.

Finally, could you edit the page that WordPress already created? 

<img width="1288" height="686" alt="image" src="https://github.com/user-attachments/assets/7aefffd4-e73f-445d-a9a8-21bf4c6cab75" />

***

# Reflection

This lab was only challenging in understanding the differences between commands and how they interact with the installation and the system as a whole. It was also important to note that a lot of the documentation given through the class was for Ubuntu version 20.04, compared to our currently installed version of 24.04

However, during the actual Docker installation, the only issue I encountered was ensuring that WordPress didn't automatically set a password. I had to restart this part because, when I was first creating my WordPress site, it automatically set a password I didn't remember. 

During this lab, I learned that Docker is an incredibly powerful tool for quickly spinning up server instances or stacks in just minutes or even seconds. Using Docker, we were able to create a WordPress server in the time it took to write the compose file and execute the run command. This is truly impressive compared to setting up a full stack for a server using multiple virtual machines (VMs) or multiple daemons on a single VM.