# Creating general use (read and execute only) directories

1. Add read and execute permissions for all users
sudo chmod o+rx <DIRECTORY>

2. Set the setgid bit to ensure group inheritance
sudo chmod g+s <DIRECTORY>

3. Set default ACLs for inheritance of permissions by new files/directories
sudo setfacl -d -m o::rx <DIRECTORY>