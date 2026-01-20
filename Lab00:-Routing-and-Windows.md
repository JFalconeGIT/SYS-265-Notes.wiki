# Overview 

This lab's focus is to build out the environment we will be working on in the SYS-265 class. It's mainly a foundational network that incorporates routing and Windows system operations, specifically Windows 2022 Server Core. 

The lab consists of the following components that we will have to further configure: 

<img width="333" height="471" alt="dummy" src="https://github.com/user-attachments/assets/0e8acbbf-af38-4c8d-bad6-a851cada2202" />

* FW01: pfsense based firewall for routing traffic between LAN and WAN. 
* WKS01: A Workstation connected to the LAN for pfsense configuration. 
* AD01: The 2022 Windows Server Core that will be configured as our Active Directory server with our domain. 
* MGMT01: Remotely managed server core system and manages Active Directory. 

Further configurations for each component of the network is explained throughout the lab steps. 

***

# Lab Steps 

## Firewall Configuration

Connect network adapters to the firewall box like in the following screenshot.  

<img width="1026" height="305" alt="Screenshot 2026-01-13 at 3 45 18 PM" src="https://github.com/user-attachments/assets/e7462222-f9a5-43db-aa6f-9ca005ff6471" />

The net0 adapter being the WAN adapter and the net1 adapter being the LAN adapter. 

Next, we can boot the fw01 machine and start doing the interface and IP configurations. We want to set the WAN interface's IP to `10.0.17.103` and be sure to set the gateway to `10.0.17.2` and allow it to be the upstream gateway. Also, be sure to configure the LAN interface IP as `10.0.5.2` like in the screenshot below. 

<img width="831" height="104" alt="Screenshot 2026-01-13 at 4 00 28 PM" src="https://github.com/user-attachments/assets/896095fb-acf8-4c03-be76-52aac20a6f54" />

Now, we want to make sure that we have connectivity. From the fw01 machine go to the shell (8), and ping google.com. 

<img width="1011" height="210" alt="Screenshot 2026-01-13 at 4 03 02 PM" src="https://github.com/user-attachments/assets/cfdfbfa2-c0b9-4720-a968-fd15566d8f77" />

***

## wks01-jayden

First we want to make sure the LAN network adapter is connected to the wks01 machine. 

<img width="937" height="569" alt="Screenshot 2026-01-15 at 9 04 04 PM" src="https://github.com/user-attachments/assets/bcef1219-b554-4630-a3b4-a3c91606c989" />

Now, we wanna rename the PC to wks01-firstname, which in my case is wks01-jayden

<img width="223" height="93" alt="Screenshot 2026-01-15 at 9 14 17 PM" src="https://github.com/user-attachments/assets/f77da47c-4b76-46ac-8552-dacd16089727" />

Then we need to create a local admin account for our own use. 

<img width="531" height="168" alt="Screenshot 2026-01-15 at 9 09 20 PM" src="https://github.com/user-attachments/assets/13f86966-8d14-4625-89cc-1f513a2b217e" />
<img width="401" height="455" alt="Screenshot 2026-01-15 at 9 17 18 PM" src="https://github.com/user-attachments/assets/5f24c03b-0abe-49b2-918a-11c36fa9fb35" />

Now we can login with our newly create account. 

<img width="464" height="477" alt="Screenshot 2026-01-15 at 9 19 50 PM" src="https://github.com/user-attachments/assets/a3b2282b-dd25-4b68-ac9c-20e7cf333e24" />

When first logging in with the new account, make sure to turn off all privacy settings. 

<img width="1065" height="684" alt="Screenshot 2026-01-15 at 9 22 18 PM" src="https://github.com/user-attachments/assets/834241e3-9cc0-4102-8a6c-53f2776df441" />

Next we need to configure the ethernet connection so we can access pfsense. The configuration can be seen below: 

<img width="480" height="498" alt="Screenshot 2026-01-15 at 9 26 49 PM" src="https://github.com/user-attachments/assets/2db01362-af21-4c72-a500-1e75abec624a" />

***

## PfSense Configuration on wks01-jayden

You can access PfSense by typing the IP shown below into a browser. 

<img width="377" height="186" alt="Screenshot 2026-01-15 at 9 28 30 PM" src="https://github.com/user-attachments/assets/4546adbf-d289-4a6b-9801-7fe82e7da54a" />

The login is admin/pfsense. When logging in follow the configuration steps and input the following: 

* Hostname:fw01-yourfirstname
* Domain: yourfirstname.local
* Primary DNS Server 8.8.8.8
* Uncheck block RFC1918 Private Networks (Step 4)

<img width="967" height="571" alt="Screenshot 2026-01-15 at 9 32 49 PM" src="https://github.com/user-attachments/assets/e466c651-215a-4629-999f-5102aa62460e" />
<img width="960" height="159" alt="Screenshot 2026-01-15 at 9 33 41 PM" src="https://github.com/user-attachments/assets/cb3ccab5-fe9a-4c99-95bb-9f7bbb1820f4" />

We can test our configurations by seeing if we can ping and resolve the default gateway IP from the wks01-jayden machine. The workstation should also be able to ping google.com. 

<img width="536" height="435" alt="Screenshot 2026-01-15 at 9 37 25 PM" src="https://github.com/user-attachments/assets/bea22138-cead-462a-86a7-6ebb8ad139dc" />
<img width="715" height="339" alt="Screenshot 2026-01-15 at 9 40 22 PM" src="https://github.com/user-attachments/assets/d216febf-8dcc-4f67-8fb4-3e049f745a12" />

***

## AD/DNS Configuration

Login to the ad01 machine and set the Network settings as follows: 
* IP:  10.0.5.5
* Netmask: 255.255.255.0
* Gateway: 10.0.5.2
* Preferred DNS: 10.0.5.2

Also set the computer name to ad01-firstname.

<img width="562" height="65" alt="Screenshot 2026-01-15 at 9 57 49 PM" src="https://github.com/user-attachments/assets/d94f3e05-c0d7-4d71-9be8-f74bc7cee7d6" />

Next we are going to use the powershell command line interface to interact with the AD instead of a GUI. 

First we want to install Active Directory and Forests. 

<img width="1064" height="564" alt="Screenshot 2026-01-15 at 10 06 50 PM" src="https://github.com/user-attachments/assets/9ddde0de-d75f-4052-91b9-cf055ae21e08" />

Now we should be able to see that we are now the domain admin for the newly created domain on ad01. 

<img width="1822" height="962" alt="image" src="https://github.com/user-attachments/assets/da440e71-eca5-42b6-834c-16dc02898e5b" />

***

## Configure mgmt01 

A server 2022 with a GUI, and will remotely manage any server core systems. Remember it should be configured with the LAN network adapter like ad01. The configurations for mgmt are as follows: 

* Using sconfig from command prompt, make updates manual
* MGMT01 should have the IP address of 10.0.5.10
* gateway of 10.0.5.2
* DNS should be set to the IP of the new DNS server (10.0.5.5) 
* Hostname should be mgmt01-firstname
* Join it to your domain

<img width="1240" height="862" alt="image" src="https://github.com/user-attachments/assets/3df0e602-f9ec-41c2-852c-65126d6b758f" />

The image above shows the mgmt01 machine joined to my domain. 

After rebooting, login to the domain instead of the local host. Below you can see the login for the Domain Admin Account for my domain jayden.local 

<img width="986" height="706" alt="image" src="https://github.com/user-attachments/assets/1f921732-9459-430b-b5ef-1ddabab5cfab" />

Next, we will need to install the following features on mgmt01: 

* Remote Server Administration tools
* Role Administration tools
* AD DS and AD LDS tools
* DHCP Server tools
* DNS Server tools
* File Server tools 

<img width="636" height="706" alt="image" src="https://github.com/user-attachments/assets/c1a68454-16a0-4137-b03d-c3959161f19d" />

Now, use server manager and add ad01 to the list of managed servers. 

<img width="1630" height="706" alt="image" src="https://github.com/user-attachments/assets/73a6df29-b350-450e-bf0f-35185066befe" />

### Domain Users 

From mgmt01, using Active Directory Users and Computers from the Server Manager page, create the following named domain users. 

* first.lastname (domain named user)
* first.lastname-adm (domain named admin)

The images below show the create of these accounts on my domain.

<img width="798" height="706" alt="image" src="https://github.com/user-attachments/assets/78c6f22a-0386-464d-a1b4-695ebeef8405" />
<img width="798" height="706" alt="image" src="https://github.com/user-attachments/assets/1f13e5df-dd9e-49d8-b9bc-7aef737626f0" />

Remember to add the -adm account to the domain admins group. 

### DNS 

Next, we need to create a Reverse Lookup Zone for the 10.0.5 network. As well as, a A record and PTR record for fw01. This is done through DNS manager still on mgmt01. 

<img width="914" height="724" alt="image" src="https://github.com/user-attachments/assets/ae6aec49-a07f-43e3-b3f6-ba0b92c07b86" />

Next, we have to manually add the PTR records for ad01 and mgmt01. 

Now, we need to logout and re-login as the -adm@yourdomain account. 

<img width="1322" height="384" alt="image" src="https://github.com/user-attachments/assets/8a15aee1-f55b-4807-a50b-7a9d19618b23" />

***

## Joining wks01 to the domain

Now joining wks01 as the named domain user isn't as simple as it can be for other joining. We need to make sure we change the DNS to 10.0.5.5 since it is the new DNS server IP. 

<img width="1822" height="1250" alt="image" src="https://github.com/user-attachments/assets/898ac12d-47a3-4f20-8a0e-c33075ca96fc" />

<img width="1134" height="364" alt="image" src="https://github.com/user-attachments/assets/8122f987-16e2-4d93-b7a4-2dabb6b9f87c" />

***

## Deliverables 

1. Invoke powershell on mgmt01 and query the active directory for your three Windows computers:

<img width="1086" height="886" alt="image" src="https://github.com/user-attachments/assets/67bfdf57-2e2c-412c-981f-2fc249838681" />

2. Enumerate your two named Domain Users (adjust filter for your name):

<img width="1376" height="808" alt="image" src="https://github.com/user-attachments/assets/de38f017-23e8-4364-82d5-6512d7da8347" />

3. Print your DNS Server address and DNS A Records:

<img width="1714" height="774" alt="image" src="https://github.com/user-attachments/assets/c5051a9e-8de9-46ca-a74c-cc60a9e17a41" />

4. Check the first 3 hops of your route.  Your network route should go through fw01's LAN interface(10.0.5.2) to the WAN default gateway 10.0.17.2 and then out through the CYBER.LOCAL default gateway on the 192.168.4.0/24 Network.  You can use the powershell or the traditional tracert method:

<img width="980" height="364" alt="image" src="https://github.com/user-attachments/assets/84552f1e-41ac-4663-8064-dc9943a423ff" /> 

5. Deliverable 3 asked for A records.  Figure out how to enumerate all the PTR records.  Provide the command and the output PTR records.  Here's what the output should look like:

<img width="1830" height="364" alt="image" src="https://github.com/user-attachments/assets/e5a728b8-15b5-4e4c-9b88-feb05e18b9ae" />

***

# Learned Items: 

## New command learned: 

`Get-DNSServerResourceRecord -ZoneName -ComputerName -RRType`

This command pulls the DNS server record of a specific domain, computer name, and record type. This makes it very easy to find all record types associated with a certain domain. 

## Windows Server Core: 

A streamlined, and in the case of this lab, a CLI-only version of Windows Server. Having the CLI only version reduces resource usage since it doesn't have to load a GUI. However, it makes it slightly harder to navigate since everything is done through commands. [Reference](https://learn.microsoft.com/en-us/windows-server/administration/server-core/what-is-server-core)

## DevOps

Integrates development and operations with the idea of enhancing collaboration, efficiency, and automation within IT teams. This continuously measures application performance. A lot of what DevOps does stems from automation. What they do is write software in small chunks so it is easier to implement both updates and deployment. It's meant to monitor, measure, and improve the working code everyday. Main example is setting up alerts for security events. 
