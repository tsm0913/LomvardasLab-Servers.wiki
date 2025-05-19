# Biweekly backups

## Initial setup

## Media folder backups

1. Run the following command. This will backup all of the home and media directories to Icarus. A log file will be saved in /media/storageA/aphrodite_admin_media/backup_logs
```bash
backup_aphrodite.sh /media/storageA/aphrodite_admin_media/backup_logs/
```

## New fastq backups
```bash
backup_new_fastqs.sh /media/storageA/aphrodite_admin_media/backup_logs/
```

# Mounted external storage

## Engram
**Description:** Engram is Zuckerman Institute's cloud storage solution. 

**Mount-point:** /mnt/Engram_Locker

To remount Engram after a reboot, copy-paste the following into Terminal and follow the prompts (note, you will have to first put in your sudo password and then your UNI password):

```bash
# MOUNT ENGRAM
echo "Please enter your UNI:"
read UNI
sudo /sbin/mount.cifs --verbose -o vers=2.1,user="$UNI",domain=adcu.columbia.edu,uid=250960,forceuid,gid=500,forcegid,file_mode=0755,dir_mode=0755,rw,noacl //locker-smb.engram.rc.zi.columbia.edu/lomvardas-locker /mnt/Engram_Locker
```

## Hermes
**Description:** Hermes is our laboratory's storage location for lightly-processed data (i.e., .bam and .bigwig files). _NB-_ it is managed by users and all users have read/write access! These data can be accessed from Aphrodite via a symlink at /media/storageB/mm10-data. 

**Mount-point:** /mnt/hermes

**Login for status check:** On the local network, visit //10.37.160.82/. User: lomvardas, Pass: smell346.

## Icarus

