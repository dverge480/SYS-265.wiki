### Documentation


Install Git on Docker01

```text
sudo apt install git 
```

Clone the repository

```text
sudo git clone https://github.com/dverge480/SYS265
```

<img width="928" height="420" alt="image" src="https://github.com/user-attachments/assets/43153039-64c2-4834-a980-418a68d433cf" />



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

<img width="606" height="216" alt="image" src="https://github.com/user-attachments/assets/9f0b790e-6f67-4ca6-80fc-571069ccb33e" />

Install Git on Windows using the defaults. The commands are the same on both Linux and Windows specifically in regards to git. Folder navigation commands may vary.

On mgmt01, clone your repo.


```text
cd ~/Path/To/Repo/SYS265
mkdir mgmt01
cd mgmt01
hostname
echo hostname >> README.md
git add .
git commit -m "added a readme"
git push

echo $(hostname) >> README.md
```


Now on docker01, pull from the repo to update it.



```text
git status
git pull
```



