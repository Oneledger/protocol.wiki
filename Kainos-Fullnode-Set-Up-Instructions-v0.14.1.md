## Summary
This document explains how to download and setup a OneLedger Fullnode for the Kainos Mainnet.


## Download and Installation Instructions
There are 3 ways to setup OneLedger node: 

1. [Build Source Code](#build-source-code)
2. [Download Released Binary](#build-source-code)
3. [Docker Image](#docker-image)

### Build source code
This document is draft based on Ubuntu 18.04,
1. Install golang v0.13+ following [instruction](https://golang.org/doc/install)
2. Install libraries
```
sudo apt-get install libleveldb-dev libsnappy-dev

sudo apt-get install gcc
```
3. Clone OneLedger protocol repo 

```
git clone "https://github.com/Oneledger/protocol.git"
```
4. build the binary 
```
cd protocol
git checkout v0.14.1
export GO111MODULE=on && make update && make install_c
```
ps: make sure $GOPATH/bin is in your executable $PATH


### Download Released Binary 
1. Download the binary
```
wget https://github.com/Oneledger/protocol/releases/download/v0.14.1/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.14.1/olfullnode
chmod +x olclient
chmod +x olfullnode
```
and then put these binary to under any place of your executable $PATH (Example: /usr/local/bin)

2. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 265c95680747d230f65e0943e6197573  olfullnode
```
```
md5sum olclient 
```
should get 
```
 99905bb2ffd35bd5d1aa977e9e324c89  olclient
```

3. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/kainos-genesis/master/genesis.json
wget https://raw.githubusercontent.com/Oneledger/kainos-genesis/master/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

4. Run the nodes
```
olfullnode node --root ./ 
```
or

5. Run the node in background creating service file
```
[Unit]
Description=olfullnode
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
#User=alertmanager
#Group=alertmanager
ExecStart=/usr/local/bin/olfullnode node --root /home/user/OLDATA > /home/user/OLDATA/fullnode.log &

#Restart=on-failure

[Install]
WantedBy=multi-user.target

```
6. start the service file and check the status
```
service olfullnode start
service olfullnode status
```

### Docker Image
TBA


### P2P configuration
Configure your "config.toml" file to make the network more stable and protect your nodes.

1. if you want your node to be connectable by others through p2p

```
  # Main address for P2P connections
  p2p_address = "tcp://<your-internal-ip>:38605"
  # Address to advertise for incoming peers to connect to
  external_p2p_address = "tcp://<your-external-ip>:38605"

```

2. if you want to hide one node with a sentry node.

get node id with
```
oflullnode show_node_id --ip
```
you will get id like 
```
3c498d34846159daa9fcf265d8a3f4dcd46641d1@127.0.0.1:38605 
```

configure the sentry and protected node like following

sentry:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<protected-node-id>@<protected-node-ip>:38605"]
  # List of peer IDs to keep private (will not be gossiped to other peers)
  private_peer_ids = ["<protected-node-id>"]

```

protected node:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<sentry-node-id>@<sentry-node-ip>:38605"]
```


