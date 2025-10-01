# Download the Columbia University VPN on your personal machine for remote access
**1. See the [linked article.](https://www.cuit.columbia.edu/install-vpn)** _NB- you must always be logged into the VPN to access the servers off of Columbia internet._

# Compute remotely via ssh

### **_On your personal machine in terminal:_**
**1. Check if you have a "private key" and "public key" file:**
```bash
ls ~/.ssh/id_rsa
ls ~/.ssh/id_rsa.pub
```
> if you do not have these files, generate a key pair by typing:
```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_rsa
chmod 644 ~/.ssh/id_rsa.pub
```
_NB- if you put in a password, you will have to enter this key password everytime you ssh._

**2. Type nano ~/.ssh/config and enter the following, replacing the placeholder with your username:**
```
Host artemis
    HostName 129.236.162.164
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

**3. Share your ssh-key with the server of choice:**
```
ssh-copy-id <YOUR_USERNAME>@artemis
ssh-copy-id <YOUR_USERNAME>@aphrodite
ssh-copy-id <YOUR_USERNAME>@persephone
```

**4. Now you can access the server by simply typing:**
```
ssh artemis
ssh aphrodite
ssh persephone
```

# Access files remotely within your local machine's file explorer using Samba
### **_On MacOS:_**

**1. In finder, type Cmd+K, or click "Go > Connect to Server"**
**2. Input one of the following, depending on the server to which you with to connect**
```
#Artemis
smb://129.236.162.164/<YOUR_USERNAME>

#Aphrodite
smb://aphrodite.lomvardas.zi.columbia.edu/media/<YOUR_MEDIA_FOLDER>/<YOUR_USERNAME>
smb://aphrodite.lomvardas.zi.columbia.edu/home/<YOUR_USERNAME>

#Persephone
smb://129.236.163.44/media/<YOUR_MEDIA_FOLDER>/<YOUR_USERNAME>
smb://129.236.163.44/home/<YOUR_USERNAME>
```

# Automatically mount server filesystem to a custom location on your local filesystem
### **_On MacOS:_**
**1. In terminal, open the auto_master file**
```bash
sudo nano /etc/auto_master
```
and paste the following line at the bottom:
```bash
/-    auto_smb    -nosuid
```
**2. Create a custom mount path on your local machine, e.g.:**
```bash
mkdir -p ~/tsmArtemis
```
**3. Create/edit the auto_smb file:**
```bash
sudo nano /etc/auto_smb
```
and add the following assign the remote directory to your local mountpoint, e.g.:**
```bash
#Replace my username with your own and the IP address with that of the server filesystem you are trying to mount
/Users/tibby/tsmArtemis   -fstype=smbfs   ://tibby@129.236.162.164/tibby
```
**4. Refresh mounts:**
```bash
sudo automount -u                     
sudo automount -vc
```
**5. Open the mount point directly once to authenticate (add your password to keychain to enable auto-connect going forward)**
```bash
open smb://tibby@129.236.162.164/tibby
```
**Now, clicking on the mountpoint should automatically mount the filesystem!**

**6. Create a new script that will be run at startup to automatically mount (if available):**
```bash
sudo nano /usr/local/bin/mount_destinations.sh
```
paste the following (with your own path):
```bash
#!/bin/bash
# Trigger autofs mount(s) for multiple network destinations

# List of autofs mount points — add new ones here
MOUNTPOINTS=(
    "/Users/tibby/tsmArtemis"
    # Add more mountpoints as needed
)

# Loop through each mount point and access it
for MOUNT in "${MOUNTPOINTS[@]}"; do
    if [ -d "$MOUNT" ]; then
        ls "$MOUNT" >/dev/null 2>&1
    fi
done
```
**7. Make the script executable:**
```bash
sudo chmod +x /usr/local/bin/mount_destinations.sh
```
**8. Run the following to generate a xml that will run the script on startup:**
```bash
nano ~/Library/LaunchAgents/com.user.mount_destinations.plist
```
paste
```bash
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.user.mount_destinations</string>
    <key>ProgramArguments</key>
    <array>
        <string>/usr/local/bin/mount_destinations.sh</string>
    </array>
    <key>RunAtLoad</key>
    <true/>
</dict>
</plist>
```
load this to automatically run on startup:
```bash
launchctl load ~/Library/LaunchAgents/com.user.mount_destinations.plist
```