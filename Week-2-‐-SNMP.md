### Setup Lab 


Figure out how to enable SNMP services on pfSense.  Fill out the SNMP Daemon settings, and pay attention to the community string.  Make sure to Bind SNMP to the LAN interface. Use your name for the System Contact. 

<img width="1015" height="318" alt="image" src="https://github.com/user-attachments/assets/a36ca476-dd11-403f-b72c-db8b89a9e3c1" />



Setup nmon01-dylan and ssh into it
<img width="645" height="136" alt="image" src="https://github.com/user-attachments/assets/e9f18cf3-ae11-48ca-a3ac-b91c46bca54c" />

execute "sudo dnf -y install net-snmp-utils" and "sudo dnf install -y dnsutils"

Now SNMP is setup.