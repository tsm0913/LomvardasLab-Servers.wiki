**_On your personal machine in terminal:_**
1. Check if you have a "private key" and "public key" file:
```bash
ls ~/.ssh/id_rsa
ls ~/.ssh/id_rsa.pub
```
> if you do not have these files, generate a key pair by typing:
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
_NB- if you put in a password, you will have to enter this key password everytime you ssh._

2. Type nano ~/.ssh/config and enter the following, replacing relevant details:
```
Host artemis
    HostName 129.236.162.70
    User <YOUR_USERNAME>
    IdentityFile ~/.ssh/id_rsa
Host aphrodite
    HostName aphrodite.lomvardas.zi.columbia.edu
    User <YOUR_USERNAME>
    IdentityFile ~/.ssh/id_rsa
Host persephone
    HostName 129.236.163.44
    User <YOUR_USERNAME>
    IdentityFile ~/.ssh/id_rsa
```