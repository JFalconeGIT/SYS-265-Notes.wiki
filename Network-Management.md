# Network Management

* Implies you are actually and proactively managing resources connected to yours network and not waiting for problems. 

* Systems can be queried about their general health: 
> * CPU Utilization 
> * Disk Utilization
> * 

## Various Methods

* SNMP - Simple Network Management Protocol (Today's Lab)

* Proprietary Agents 

* Log Centric systems

* Homegrown

***

## SNMP Basics

* Usually the least common denominator for Network Management 

* Version 1 + 2 == not secure 

* A community string is basically a password, sent in clear text and defaulted to "public", is used to access Read-Only resources. 

HTTP uses port 80, HTTPS uses port 443. Unencrypted vs. encrypted

***

## Database Driven

Three main components: 

1. Managed Device 
2. SNMP Service/Agent (Runs on the Device) 
3. Network Management System

Management Information Base 


***

## Ports and Protocols

pfsense supports SNMP, and when enabled, it will listen for requests to port 161/UDP. An external system (typically a management system) will use an SNMP client to query fw01 for SNMP based information. **Client > Server pull method.** SNMP Get/Set requests.

## Traps 

