# Overview: 

This lab will go through the configuration of SNMP services on fw01, web01, and ad01. We will configure a network monitoring system called nmon01, where we will query our systems for SNMP properties. 

## SNMP 

SNMP stands for Simple Network Management Protocol, and is an internet standard protocol for both collecting and organizing data about managed devices on IP networks. It is also used for modifying that information to change device behavior. SNMP is mainly used in network management for monitoring, and what it does is expose management data in the form of variables on the managed systems organized in MIB, or a Management Information Base. These variables can be remotely queried by managing either application or commands. A lot of this will be scene in the lab below. 

There's three main versions of SNMP: 

* SNMPv1 - The original version
* SNMPv2
* SNMPv3

SNMP operates using a client/server pull method, listening on port 161/UDP. It responds to events, known as "traps," using port 162/UDP. SNMP utilizes a community string—essentially a password—which is sent in clear text and is often set by default to “public” to access read-only resources. The protocol involves three main components: the managed device, the SNMP service or agent (running on the device), and the network management system. Data collected by SNMP is stored in the Management Information Base (MIB), which contains a hierarchical list of Object Identifiers (OIDs).

***

## Prereqs: 

* Set up web01 with configurations: 
> * 10.0.5.200/24 
> * web01-name

* AD is happy and DNS Names are resolving properly

***

# Configure fw01's SNMP Service:

Configure SNMP services on pfsense on wks01. Fill out the rest of the SNMP daemon settings, and pay attention to the community string specifically. Also make sure to bind the SNMP to the LAN interface, and use your name for the system contact. 

<img width="1852" height="1094" alt="image" src="https://github.com/user-attachments/assets/e5c2b9ac-9e80-41ca-8d10-31b384af50f8" />

***

# Configure nmon01:

* Configure nmon01 with configurations: 
> * 10.0.5.11/24 
> * DNS - 10.0.5.5 
> * Domain name 
> * hostname
> * create named user 
> * disable root ssh
> * manage with ssh from mgmt01

Use this [link](https://github.com/JFalconeGIT/Sys-255-Notes/wiki/LAB-3-‐-Linux-Configuration) for help in configurations. 

***

# Install and Test SNMP Client on nmon01: 

<img width="1838" height="1102" alt="image" src="https://github.com/user-attachments/assets/b7c36aec-d959-4944-8436-b5db0c01a58f" />

## Deliverable 1: 

Take a screenshot of the output that shows some of the SNMP values from fw01 (note the nslookup to make sure of the hostname).

<img width="1852" height="1094" alt="image" src="https://github.com/user-attachments/assets/022e0765-02c5-47e7-9560-18b7f2ddede2" />

***

# Install SNMPD (a SNMP Server) on web01: 

Now use web01 to install the SNMP Server tools. 

<img width="1852" height="1094" alt="image" src="https://github.com/user-attachments/assets/63840153-7387-4745-9ef0-a7cf637bed35" />

However, the default SNMP configuration doesn't suit our needs, so make a backup of the configuration and create a new blank version. `/etc/snmp/snmpd.conf`

<img width="1852" height="1104" alt="image" src="https://github.com/user-attachments/assets/3594e0c0-0446-4e31-aac6-81b8de75bbe8" />

Edit your new snmpd.conf to reflect the following contents (these should be the only four lines in the file):

<img width="1852" height="222" alt="image" src="https://github.com/user-attachments/assets/50b1ccf8-311f-4da4-9ea0-bd4af2e4ec49" />

Next, do the following: 

* enable and start the snmpd service
* check the status of the snmpd service and debug any errors
* allow port 161/udp or the snmp service through the firewall permanently
* From nmon01, query web01

<img width="1852" height="534" alt="image" src="https://github.com/user-attachments/assets/3aeb0425-f2c4-4e44-90bb-c9c79fb091c4" />

<img width="1852" height="254" alt="image" src="https://github.com/user-attachments/assets/e6a7ef65-ed50-474b-99f4-28355281c14d" />

## Deliverable 2: 

Provide the output from the following command run on nmon01.

<img width="1852" height="1090" alt="image" src="https://github.com/user-attachments/assets/504523d7-d5b6-4056-9f29-2d19bc270538" />

***

# Install SNMP Service on AD01:

Figure out how to install the SNMP Service feature on AD01 using Server Management through mgmt01. 

<img width="1852" height="1090" alt="image" src="https://github.com/user-attachments/assets/11f3c5c6-011e-411f-ad44-4981b77aad41" />

***

# Install SNMP Tools on MGMT01:

Figure out how to install the SNMP-Tools Remote Administration Feature on MGM01

<img width="1852" height="1090" alt="image" src="https://github.com/user-attachments/assets/a17cab5c-ed10-4283-8111-5f8860c4d31e" />

***

# Enable Remote Management on AD01:

Remote Computer Management doesn't work immediately for our remote AD01 Server due to firewall restrictions as seen in the error message. 

<img width="1852" height="1090" alt="image" src="https://github.com/user-attachments/assets/2835fa5a-83fc-4311-93e1-468fd107690b" />

You will need to fix this by invoking a remote PowerShell session with AD01 from mgmt01. 
Change the firewall rules by enabling the "Remote Event Log Management" Firewall group.

<img width="1852" height="122" alt="image" src="https://github.com/user-attachments/assets/20616159-201a-4190-887d-1afc434ab153" />

Now try the Remote Computer Management session again and the error should go away. 

<img width="1464" height="1050" alt="image" src="https://github.com/user-attachments/assets/b30184ad-0925-4e5d-8514-43860c1fc94e" />

***

# SNMP Service Security Properties on AD01

Adjust the SNMP service properties on AD01 to add the SYS265 community string and limit queries to those from nmon01. Restart the SNMP Service on ad01: 

<img width="1464" height="1050" alt="image" src="https://github.com/user-attachments/assets/ea9b3f6a-9e27-4a5c-b7c6-008330cb1146" />

***

# Query AD01 from nmon01: 

Find out how much snap information is available. 

## Deliverable 3: 

Provide the output of the SNMP system values on ad01 with the following command. 

<img width="1424" height="740" alt="image" src="https://github.com/user-attachments/assets/69b33407-6ba5-43fc-90dd-20f00a7dba98" />

***

# Capturing snmp packets nmon01->web01: 

On web01, run [tcpdump](https://www.tcpdump.org/manpages/tcpdump.1.html) listening to your primary interface, port 161 (udp/tcp), capturing 10 packets and dumping the packets in [ASCII](https://en.wikipedia.org/wiki/ASCII) format. On nmon01, run your previous system query against web01.

## Deliverable 4.  Provide a screenshot from the tcpdump session on web01 that shows the clear text community string:

<img width="1830" height="1102" alt="image" src="https://github.com/user-attachments/assets/02b0a017-d0fc-4066-b8b6-f31e6f066d58" />

***

