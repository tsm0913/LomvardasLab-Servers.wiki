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

# Setting user limits
1. Create a cgroup for managing users
```
sudo mkdir /sys/fs/cgroup/user_jobs
```

2. Set a memory limit (e.g. 96GB).
```
echo $((96 * 1024 * 1024 * 1024)) | sudo tee /sys/fs/cgroup/user_jobs/memory.max
```

3. Set a CPU core limit (e.g. 16).
```
echo "1600000 100000" | sudo tee /sys/fs/cgroup/user_jobs/cpu.max
```

4. Add current and future user processes to the cgroup:
```
cat /sys/fs/cgroup/cgroup.procs | sudo tee /sys/fs/cgroup/user_jobs/cgroup.procs
echo "+memory +cpu" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
```

5. Exclude job scheduler
```
```