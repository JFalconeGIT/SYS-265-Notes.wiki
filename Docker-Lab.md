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

`sudo passwd champuser
cd /etc/netplan
sudo vi 00-installer-config.yaml`

<img width="936" height="596" alt="image" src="https://github.com/user-attachments/assets/cd136e73-7ade-405e-96bf-ea9d0e6ed38f" />

and use the following command to save and confirm the settings: 

`sudo netplan apply 
ip addr 
ip route show`

[Resource](https://gal.vin/posts/2023/ubuntu-static-ip/)

***

## Hostname Configs: 

`cd ~
cd /etc/netplan
sudo vi /etc/hostname`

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

`sudo adduser jayden
sudo usermod -aG adm jayden 
sudo adduser jayden sudo 
id jayden
su - jayden`

***

## Disable the SSH root login: Ubuntu 20.04 Cloud Server

`sudo vi /etc/ssh/sshd_config`

> * PermitRootLogin - replace yes with no

Save and reset the service - `service ssh restart` `service ssh start`

***

## Adding docker01 to realm 

`sudo apt-get install realmd
realm discover jayden.local`

* Install all the required packets listed in this output. In my use case, run the following:

`sudo apt-get update
sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
sudo realm join jayden.local`

***

# Deliverable 1 
Screenshot showing PuTTY or powershell SSH session from mgmt01 (use hostname, not ip address).  Elevate to root using sudo -i and within the session, ping champlain.edu.

<img width="1306" height="1406" alt="image" src="https://github.com/user-attachments/assets/31ec46d5-fa52-4b3d-9aed-013ba75ee2df" />

***

# Install Docker 

I will be using instructions for steps 1-3. These instructions can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04), and [here](https://docs.docker.com/engine/install/ubuntu/)

***

# Deliverable 2  
Confirm the Docker Service is running and provide a screenshot.

<img width="1269" height="765" alt="image" src="https://github.com/user-attachments/assets/ee0527fb-947a-4454-9049-e75a74450d8a" />

***

# Deliverable 3
Confirm that your sudo user can access and print version information by taking a screenshot.

<img width="1014" height="996" alt="image" src="https://github.com/user-attachments/assets/d942a983-6a07-4ac6-ba80-e0c15b633285" />

## [Executing the Docker Command Without Sudo](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-22-04#step-2-executing-the-docker-command-without-sudo-optional)

***

# Deliverable 4
After running the docker hello world application as your named user & providing a screenshot, explain what has happened?

<img width="1284" height="980" alt="image" src="https://github.com/user-attachments/assets/34057826-d057-4ecb-895c-cd647e1c891e" />

In the screenshot above, the system can't find the Hello World file locally, so it turns to Docker's repository to pull and display it.

***

