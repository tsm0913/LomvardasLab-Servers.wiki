# Re-mounting external storage

## Engram
Engram is Zuckerman Institute's cloud storage solution. It is mounted at **/mnt/Engram_Locker**

To remount Engram after a reboot, copy-paste the following into Terminal and follow the prompts (note, you will have to first put in your sudo password and then your UNI password):

```bash
# Prompt the user for input
echo "Please enter your UNI:"
read UNI
sudo /sbin/mount.cifs --verbose -o vers=2.1,user="$UNI",domain=adcu.columbia.edu,uid=250960,forceuid,gid=500,forcegid,file_mode=0755,dir_mode=0755,rw,noacl //locker-smb.engram.rc.zi.columbia.edu/lomvardas-locker /mnt/Engram_Locker
```

## Hermes

## Icarus