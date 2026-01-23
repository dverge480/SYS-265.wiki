### Setup Lab 


Figure out how to enable SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 

<img width="1015" height="318" alt="image" src="https://github.com/user-attachments/assets/a36ca476-dd11-403f-b72c-db8b89a9e3c1" />



Setup nmon01-dylan and ssh into it
<img width="645" height="136" alt="image" src="https://github.com/user-attachments/assets/e9f18cf3-ae11-48ca-a3ac-b91c46bca54c" />

execute "sudo dnf -y install net-snmp-utils" and "sudo dnf install -y dnsutils"

Now SNMP is setup.

On Web01-Dylan install snmp using these commands:

<img width="402" height="219" alt="image" src="https://github.com/user-attachments/assets/57e90b89-325d-4832-a6e8-56c8aec9d114" />



Install SNMP Service on AD, and SNMP Tools on MGMT. Go to the service on both Computer Management > Security > Add the group SYS265.

Enable Remote Management on AD01 with Remote PowerShell as well.
