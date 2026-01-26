# Overview

The next task in class is to setup DHCP for our domain. In the instruction we have free range of how we set up DHCP, but need to still obtain specific screenshots for our deliverables. The setup of the DHCP should be as follows: 

* Scope: .150-.175 
* CIDR: /24
* GW: FW's LAN
* Use DNS 

***

# DHCP Setup Through Pfsense

Pfsense makes setting up a DHCP server extremely simple. All you need to do is input the the settings into the specific input boxes, all of which can be show in the screenshots below.

<img width="1946" height="488" alt="image" src="https://github.com/user-attachments/assets/36e21908-bac5-44a0-9bcc-ea11ae4b321b" />

<img width="1944" height="554" alt="image" src="https://github.com/user-attachments/assets/b64c9405-2bd6-4fa9-b7a7-633259d77ee4" />

<img width="1946" height="320" alt="image" src="https://github.com/user-attachments/assets/0711eb8d-fcb9-41ff-944e-c1e7f056aaee" />

Now all we have to do is set the IPv4 configuration to automatic, using network configuration in the settings, and the DHCP server should do the rest of the work. 

<img width="1368" height="1086" alt="image" src="https://github.com/user-attachments/assets/c2d9cda8-48b9-44cf-8d10-c429fa6c251b" />

You can double check that everything was configured properly using Windows PowerShell, which you can see both the command and configuration in the first deliverable below. 

***

# Deliverables 

## Deliverable 1: Log into wks01 as your named domain admin and configure the Network Adapter such that the IP address and DNS server are retrieved automatically from your new DHCP server.

<img width="1412" height="842" alt="image" src="https://github.com/user-attachments/assets/2b1b9e26-f866-47ab-a73a-96f32cb7cf1d" />


## Deliverable 2: You want to display some relevant data elements, the way you want to (instead of default screen outputs). Create a focused Powershell script “dhcp_check.ps1” (with relevant code comments) which provides at least the relevant data elements below: 
* Named Domain User
* IPv4 Address
* DHCP Server’s IP
* Gateway’s IP 
* DNS’s IP

A link to the PowerShell script can be found [here.](https://github.com/JFalconeGIT/SYS-265-Notes/blob/main/DHCP.ps1) The output can be seen below: 

<img width="1124" height="202" alt="image" src="https://github.com/user-attachments/assets/19fe6274-30fb-4329-90eb-96cffb10a4a0" />

