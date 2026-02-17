### Documentation


Install Git on Docker01

```text
sudo apt install git 
```

Clone the repository

```text
sudo git clone https://github.com/dverge480/SYS265
```

Go to the Github website and generate a private token. Execute the following commands to use that token to authorize access to your github:

```text
git remote -v

git remote set-url origin https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```

Now you should have a SYS-265 folder. Copy your netplan, hosts, and other essential information about the docker config into the folder. Most of these should be in the /etc folder on your Linux machine.