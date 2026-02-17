### Documentation


Install Git on Docker01

```text
sudo apt install git 
```

Clone the repository

```text
sudo git clone https://github.com/savannahc502/SavC-TechJournal-SYS265
```

Go to the Github website and generate a private token. Execute the following commands to use that token to authorize access to your github:

```text
git remote -v

git remote set-url origin https://USERNAME:TOKEN@github.com/USERNAME/REPOSITORY
```