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

2. Set a memory limit (e.g. 64GB).
```
echo $((64 * 1024 * 1024 * 1024)) | sudo tee /sys/fs/cgroup/user_jobs/memory.max
```

3. Set a CPU core limit (e.g. 8).
```
echo "800000 100000" | sudo tee /sys/fs/cgroup/user_jobs/cpu.max
```

4. Add current and future user processes to the cgroup:
```
cat /sys/fs/cgroup/cgroup.procs | sudo tee /sys/fs/cgroup/user_jobs/cgroup.procs
echo "+memory +cpu" | sudo tee /sys/fs/cgroup/cgroup.subtree_control
```

5. Exclude job scheduler
```
sudo mkdir -p /sys/fs/cgroup/pbs_daemons
echo "max" | sudo tee /sys/fs/cgroup/pbs_daemons/memory.max
echo "max" | sudo tee /sys/fs/cgroup/pbs_daemons/cpu.max
```
Get PIDs for daemons:
```
pgrep pbs_server
pgrep pbs_sched
pgrep pbs_mom
```
Move PBS Daemons to new CGroup for each ID

Create startup script (in src)

Make it executable
```bash
sudo chmod +x /usr/local/bin/move_pbs_to_cgroup.sh
```

Create systemd service file
```
sudo nano /etc/systemd/system/move_pbs_to_cgroup.service
```

Add the following
```
[Unit]
Description=Move PBS daemons to the pbs_daemons cgroup
After=network.target

[Service]
Type=oneshot
ExecStart=/home/artemis_admin/server_management/src/scripts/pbsExemption
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Reload systemd
```
sudo systemctl daemon-reload
```

Enable the service so that it runs automatically at boot:
```
sudo systemctl enable move_pbs_to_cgroup.service
```

Start the service immediately:
```
sudo systemctl start move_pbs_to_cgroup.service
```

# Job scheduler

Artemis is set up to use openpbs as a job scheduler.

## Installation

1. Download dependencies
```bash
sudo apt install -y gcc make libtool libhwloc-dev libx11-dev libxt-dev libedit-dev libical-dev ncurses-dev libssl-dev libboost-dev libboost-system-dev libboost-thread-dev libpq-dev libcjson-dev swig

```

2. Download source code
```
wget https://github.com/openpbs/openpbs/archive/refs/heads/master.zip
unzip master.zip
cd openpbs-master
```

3. Build and install
```
./autogen.sh
./configure --prefix=/opt/pbs
make -j$(nproc)
sudo make install
```

4. set up


