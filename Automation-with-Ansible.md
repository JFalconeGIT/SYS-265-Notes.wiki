# **Automation with Ansible**

Systems Administration 1 featured a brief introduction to automating Linux administration with Ansible.  We will extend this in Systems Administration 2 to include more advanced topics and Windows. We will control our heterogeneous server environment using Ansible on Ubuntu.

***

# Prereqs:

## Proxmox Environment: 

We will no longer need web01, nmon01, and docker01. However, we will still need ad01, fw01, mgmt01, and wks01. 

## Linux Accounts:

* On controller - Create a named sudo user (name), and another sudo user named "deployer" 

***

# Flight Check and Deliverable 1:

A screenshot similar to the one below showing an SSH session from mgmt01 to controller, and within that session, a DNS lookup for controller against ad01, pinging ansible1, ansible2, and champlain.edu

<img width="1502" height="994" alt="image" src="https://github.com/user-attachments/assets/7b879f3b-1a2c-4158-a245-f088f0414a9c" />

# Deliverable 2: 

Within your ssh login as a named sudo user, use sudo su - deployer to switch to the deployer user.  Provide a screenshot similar to the one below.

<img width="824" height="146" alt="image" src="https://github.com/user-attachments/assets/171bae25-0695-4cf4-bb8a-4f672634266a" />

***

# Installing Ansible:

The command to install Ansible is as follows: 

`sudo apt install ansible sshpass python3-paramiko`

# Deliverable 3: 

Provide a screenshot similar to the one below, indicating a successful ansible installation:

<img width="1722" height="368" alt="image" src="https://github.com/user-attachments/assets/272760bd-ff61-481b-a24d-2b225afaf478" />

Next, create /etc/sudoers.d/sys265 on all of the Linux systems. 

<img width="948" height="114" alt="image" src="https://github.com/user-attachments/assets/efc61da2-e808-40d2-b104-9ee8ea9e2b72" />

Now, as the deployer user on controller01, create an RSA keypair with a passphrase-protected private key and, using ssh-copy-id, add deployer01@controller's public key to the deployer accounts on ansible01 and ansible02. 

An SSH agent allows you to decrypt your private key, in this case, for 4 hours, so that you only have to type your passphrase once every four hours. The eval command will check whether ssh-agent is running; if not, it will start it.

# Deliverable 4:

Demonstrate passwordless SSH with RSA authentication to both ansible1 and ansible2 from the controller. Provide a screenshot similar to the one below showing passwordless authentication, followed by passwordless elevation to root on each system.

<img width="884" height="620" alt="image" src="https://github.com/user-attachments/assets/50a6fd0c-0654-471e-9d69-d329a11a2172" />

***

# First Run: 

Setup the following directory hierarchy and inventory file on controller-(name). Ansible01-(name) and ansible01-(name) resolve via DNS. Also, be sure to run the Ansible ping module. 

<img width="1278" height="878" alt="image" src="https://github.com/user-attachments/assets/b1de0b29-d810-4c49-8a6b-99c097a6ce43" />

## Bonus Question: 

Run this while capturing via tcpdump. Describe what the packets tell you.

The tcpdump packets will show how Ansible communicates with the managed hosts, ansible01 and ansible02, in this case. The packets also show that the Ansible ping module is not the same as an ICMP ping. 