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

To push the changes, go to your SYS-265 folder and execute the following:


```text
git config user.email ___
git config user.name dverge480
git add .
git commit -m "added a README.md file" 
git push
```


Install Git on Windows using the defaults. The commands are the same on both Linux and Windows specifically in regards to git. Folder navigation commands may vary.