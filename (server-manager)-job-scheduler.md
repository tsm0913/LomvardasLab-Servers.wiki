Artemis is set up t ouse openpbs as a job scheduler.

# Installation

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


