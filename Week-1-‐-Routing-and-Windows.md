This lab covers environment setup and VM configuration.

### Lab

WAN IP: 10.0.17.119 (em0)
LAN IP: 10.0.5.2 (em1)
Upstream IP: 10.0.17.2

<img width="388" height="40" alt="{7F9A478E-4EF5-40CC-B9EE-EB6E9A3F804F}" src="https://github.com/user-attachments/assets/54163b70-6079-418d-982e-de2d4d288edb" />


We know the firewall is connected to the internet because we can ping google.com.

<img width="406" height="81" alt="{65948F4A-1CE0-4CC1-B693-E0C37785A9DB}" src="https://github.com/user-attachments/assets/6111b373-3903-42bd-a402-a7c1caa2b0c8" />


After adding a local user and configuring the Ethernet, the ping to the default gateway is successful. 

<img width="506" height="306" alt="image" src="https://github.com/user-attachments/assets/02add90e-903f-4391-ad3c-708b56a35e9b" />

Now we will configure AD01.
IP:  10.0.5.5
	Netmask: 255.255.255.0
	Gateway: 10.0.5.2
	Preferred DNS: 10.0.5.2
Computer Name:  ad01-yourname
Manual Windows Update

<img width="638" height="205" alt="image" src="https://github.com/user-attachments/assets/1a0cad07-9fbc-4b81-a4f9-76be122eaa3a" />


<img width="575" height="462" alt="image" src="https://github.com/user-attachments/assets/33b693c1-aeea-42d9-bca4-aa0c1c70e288" />

Now install AD Core through cmd line.

<img width="880" height="236" alt="image" src="https://github.com/user-attachments/assets/a23d996d-dabc-4e44-9798-a1f5e4eb46a9" />



Now on mgmt-01:

Using sconfig from command prompt, make updates manual
MGMT01 should have the IP address of 10.0.5.10
gateway of 10.0.5.2
DNS should be set to the IP of the new DNS server
Hostname should be mgmt01-firstname
Join it to your domain

<img width="958" height="343" alt="image" src="https://github.com/user-attachments/assets/938e53b8-5dfb-4d7b-9ba4-be5dd41b9862" />

Now add AD01 to mgnmt server

<img width="887" height="93" alt="image" src="https://github.com/user-attachments/assets/b1af2bf2-e3d7-4203-a1e0-03c6268795d7" />

Create the AAAA and PTR records on the AD01 DNS Manager


