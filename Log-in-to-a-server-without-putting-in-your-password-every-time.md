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