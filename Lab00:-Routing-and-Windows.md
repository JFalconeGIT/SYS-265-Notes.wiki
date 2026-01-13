# Overview 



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

