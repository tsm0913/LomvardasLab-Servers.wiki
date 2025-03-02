# User groups

artemis-admins: have access to backup scripts, etc.

To create a new user group:

```bash
#Create group
sudo groupadd <GROUP>
#Add user to group
sudo usermod -aG <GROUP> <USERNAME>
```

To give the group ownership over a directory:
```bash
sudo chown -R :<GROUP> <PATH_TO_DIR>
sudo chmod -R 775 <PATH_TO_DIR>
sudo chmod g+s <PATH_TO_DIR>
```