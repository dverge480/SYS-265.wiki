### Lab

```text
sudo /etc/netplan
sudo vi 00-installer-config.yaml
```


<img width="379" height="246" alt="image" src="https://github.com/user-attachments/assets/6fcc2f05-09e9-49c7-a265-38a40756c58c" />

```text
sudo netplan apply
ip addr
ip route show
```

<img width="1262" height="413" alt="image" src="https://github.com/user-attachments/assets/ff7cea4c-d7c2-4b33-aa42-93059134c10b" />

```text
cd ~
cd /etc/netplan
sudo vi /etc/hostname
```

ubuntu should be the only phrase in the file, change it to docker01-dylan

```text
sudo vi /etc/cloud/cloud.cfg
```

<img width="678" height="58" alt="image" src="https://github.com/user-attachments/assets/d7e9cadc-2a78-437e-9cdd-019c3cd48afb" />


### Adding Docker to the Realm
```text
sudo apt-get install realmd
realm discover dylan.local
```
Install further packages

```text
sudo apt-get update
sudo apt install sssd sssd-tools libnss-sss libpam-sss adcli samba-common-bin oddjob oddjob-mkhomedir packagekit
sudo realm join dylan.local
```

### Test Connectivity


<img width="726" height="622" alt="image" src="https://github.com/user-attachments/assets/7c7ea8bd-f187-45ee-83f6-fd07ebcef6f7" />


### Installing Docker

```text
sudo apt install -y ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
sudo apt install docker-ce
sudo systemctl status docker
```




<img width="1290" height="391" alt="image" src="https://github.com/user-attachments/assets/f7152989-12a2-46d0-b68f-870962af27cd" />



Verify Docker compose is installed:

<img width="638" height="141" alt="image" src="https://github.com/user-attachments/assets/afefa0f3-15a8-4ebd-abdd-ca30a6a07b4f" />



