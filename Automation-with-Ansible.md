# **Automation with Ansible**

Systems Administration 1 featured a brief introduction to automating Linux administration with Ansible. We will extend this in Systems Administration 2 to include more advanced topics and Windows. We will control our heterogeneous server environment using Ansible on Ubuntu.

***

# Prereqs:

## Proxmox Environment: 

We will no longer need web01, nmon01, and docker01. However, we will still need ad01, fw01, mgmt01, and wks01. 

## Linux Accounts:

* On controller - Create a named sudo user (name), and another sudo user named "deployer." 

***

# Flight Check and Deliverable 1:

A screenshot similar to the one below showing an SSH session from mgmt01 to controller, and within that session, a DNS lookup for controller against ad01, pinging ansible1, ansible2, and champlain.edu

<img width="1502" height="994" alt="image" src="https://github.com/user-attachments/assets/7b879f3b-1a2c-4158-a245-f088f0414a9c" />

# Deliverable 2: 

Within your SSH login as a named sudo user, use sudo su - deployer to switch to the deployer user. Provide a screenshot similar to the one below.

<img width="824" height="146" alt="image" src="https://github.com/user-attachments/assets/171bae25-0695-4cf4-bb8a-4f672634266a" />

***

# Installing Ansible:

The command to install Ansible is as follows: 

`sudo apt install ansible sshpass python3-paramiko`

# Deliverable 3: 

Provide a screenshot similar to the one below, indicating a successful Ansible installation:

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

Set up the following directory hierarchy and inventory file on the controller-(name). Ansible01-(name) and ansible01-(name) resolve via DNS. Also, be sure to run the Ansible ping module. 

<img width="1278" height="878" alt="image" src="https://github.com/user-attachments/assets/b1de0b29-d810-4c49-8a6b-99c097a6ce43" />

## Bonus Question: 

Run this while capturing via tcpdump. Describe what the packets tell you.

The tcpdump packets will show how Ansible communicates with the managed hosts, ansible01 and ansible02, in this case. The packets also show that the Ansible ping module is not the same as an ICMP ping. 

Try a few ad-hoc operating system commands like the ones below.

# Deliverable 5:

Provide a screenshot of one of your executed commands (not id)

<img width="2110" height="1190" alt="image" src="https://github.com/user-attachments/assets/37e519d2-444e-4425-b2ed-11c1c0128deb" />

Update your inventory to categorize your ansible2 host by type. Then test ping against just the hosts under the [webmin] tag.

<img width="1278" height="486" alt="image" src="https://github.com/user-attachments/assets/27915114-ffd0-4a15-ba70-39fb2d57b950" />

***

# webmin Playbook Installation 

Ansible Galaxy is similar to Docker Hub and hosts a rich set of Ansible roles and playbooks. We are going to use a relatively simple script that installs an administration tool on the Rocky server.

<img width="1604" height="296" alt="image" src="https://github.com/user-attachments/assets/d7f84bb4-4411-4b23-9a6c-2aa733e7e947" />

**or for the updated role**

<img width="1604" height="296" alt="image" src="https://github.com/user-attachments/assets/87bec102-a9d0-49d9-8c6a-b046e086a1e1" />

Configure the inventory so that ansible2 is in the webmin group. Create a playbook named webmin.yml in the roles directory with the displayed content. Also, YAML formatting is similar to Python in its use of spaced indentation.

<img width="994" height="554" alt="image" src="https://github.com/user-attachments/assets/759c2ab5-ba2b-4433-aac7-a798e97c756e" />

The supplementary `tasks` section was added to address the role's improper management of the CentOS/Rocky firewall.

# Run the Playbook:

<img width="2520" height="1396" alt="image" src="https://github.com/user-attachments/assets/31ccbf99-0363-429c-8cfa-35382b31313e" />
<img width="2520" height="670" alt="image" src="https://github.com/user-attachments/assets/798d20ae-b3ef-4b96-bc65-ccc5600524d4" />

***

# Login to webmin as root@ansible02

<img width="2520" height="670" alt="image" src="https://github.com/user-attachments/assets/8c990f54-faa5-429d-b3a2-80113f0f8ce7" />

# Deliverable 6: 

Screenshot of the Webmin web interface logged in as root at https://ansible2-yourname.yourname.local:10000

<img width="2564" height="1524" alt="image" src="https://github.com/user-attachments/assets/58e7fcf5-11a2-48d6-a533-e0626740148f" />

***

# Ansible Galaxy

Go to galaxy.ansible.com and spend some time looking for roles that are built for your server's OS family. 

# Deliverable 7:

Deploy a different role to ansible1. Provide a screenshot of your successful playbook execution.

<img width="2564" height="1524" alt="image" src="https://github.com/user-attachments/assets/ecee0c3e-b8ae-4543-a158-cb2aa99035d0" />
<img width="2508" height="1442" alt="image" src="https://github.com/user-attachments/assets/1d3ceb09-ea93-4dee-b0e8-9c6025f4e4c4" />

# Deliverable 8:

Provide a screenshot of your new service functionality from a remote client perspective.

<img width="2508" height="712" alt="image" src="https://github.com/user-attachments/assets/5d9e5051-dfd9-471e-b7b6-81238923a9a2" />

***

# Windows Automation:

## Preparing mgmt01 for Ansible:

In the Spring of 2021, Microsoft started using SSH services on Windows Systems in lieu of WinRM. 

If installing doesn't go as planned, then there are two usual solutions:

1) It is possible that the Windows Update service needs to be automatically enabled and the host restarted.

2) Navigate through OpenSSH's GitHub to select and install the correct .msi installer file, which bypasses the Windows Update Service enablement. 

## Make sure OpenSSH is running on mgmt01:

<img width="2508" height="472" alt="image" src="https://github.com/user-attachments/assets/ba1c1449-8580-4e69-8275-b8b3c7f8483a" />

## Set Powershell as the Default SSH Shell:

<img width="2508" height="472" alt="image" src="https://github.com/user-attachments/assets/d7fc4a62-5804-4322-8e49-aa860c26bbff" />

# Deliverable 9:

SSH into mgmt01 from controller.

<img width="1280" height="112" alt="image" src="https://github.com/user-attachments/assets/3ec8e043-5337-42a8-9030-f3bd498d638d" />
<img width="1446" height="210" alt="image" src="https://github.com/user-attachments/assets/f21592e1-7cd0-4edf-a1ce-a2a5935b0161" />

Update your inventory file to add a new group called Windows with mgmt01-yourname as the host in that group. Also include the variables associated with that group [windows:vars].

<img width="1486" height="280" alt="image" src="https://github.com/user-attachments/assets/a3902f28-ab2b-480a-aa7a-c7263cc7938b" />

# Deliverable 10:

Show a successful win_ping from controller to mgmt01.

<img width="2094" height="280" alt="image" src="https://github.com/user-attachments/assets/6f56d395-3d5b-4354-a6b1-63ab3ffa682a" />

***

# Software deployment using win_chocolatey

Construct a new playbook within the roles directory called windows_software.yml.  This is a simple playbook that uses built-in ansible functionality as opposed to a downloaded role.  The list of tasks below will use a module called win_chocolatey which is a package manager for Windows similar to apt-get or yum that is becoming more popular in enterprises.

# Deliverable 11: 

Provide a screenshot showing the successful playbook run and software installation.

<img width="2396" height="588" alt="image" src="https://github.com/user-attachments/assets/17826642-1533-4bcc-b185-aa0b08d5a812" />

See if you can figure out how to add the Notepad++ for windows package to wks1 and mgmt01.  Rerun your playbook.  

# Deliverable 13: 

Provide a screenshot from an ssh session to mgmt01 that displays installed packages similar to the one below, notepad++ should be there.

<img width="1436" height="574" alt="image" src="https://github.com/user-attachments/assets/6d03c2de-bf87-4972-b049-5bcd758ab430" />

