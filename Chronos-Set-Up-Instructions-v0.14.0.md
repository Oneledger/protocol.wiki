## Summary
This document explains how to download and setup a OneLedger node for the Chronos Testnet.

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
```
3. Clone OneLedger protocol repo 

```
git clone "https://github.com/Oneledger/protocol.git"
```
4. build the binary 
```
cd protocol
export GO111MODULE=on && make update && make install_c
```
5. Initialize the node 
```
cd $OLDATA # replace $OLDATA to any place that you want to run the node.
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/blob/master/v0.14.0/genesis.json
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/blob/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```
6. Run the nodes
```
olfullnode node --root ./ 
```
or 
```
# if you configured OLDATA="the folder where the node should be running at"
wget github.com/Oneledger/chronos-genesis/blob/master/v0.14.0/start.sh
./start.sh

```
ps: make sure $GOPATH/bin is in your executable $PATH


### Download Released Binary 
1. Install necessary libraries
```
sudo apt-get install libleveldb-dev -y
```
2. Download the binary
```
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olfullnode
chmod +x olclient
chmod +x olfullnode
```
and then put these binary to under any place of your executable $PATH

3. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 9dfbb55795c0b3a5bd9ad87c3a590d87  olfullnode
```
```
md5sum olclient 
```
should get 
```
 171360b33cb0af2fb5537d76f238fc6c  olclient
```

4. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/v0.14.0/genesis.json
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

5. Run the nodes
```
olfullnode node --root ./ 
```
or 
```
# if you configured OLDATA="the folder where the node should be running at"
wget github.com/Oneledger/chronos-genesis/blob/master/v0.14.0/start.sh
./start.sh

```

### Docker Image
TBA


### P2P configuration
1. if you want your node to be connectable by others through p2p

```
  # Main address for P2P connections
  p2p_address = "tcp://<your-internal-ip>:26605"
  # Address to advertise for incoming peers to connect to
  external_p2p_address = "tcp://<your-external-ip>:26605"

```

2. if you want to hide one node with a sentry node 
Get node id with
```
oflullnode show_node_id --ip
```
you will get id like 
```
3c498d34846159daa9fcf265d8a3f4dcd46641d1@127.0.0.1:26605 
```
configure the sentry and protected node like 
sentry:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<protected-node-id>@<protected-node-ip>:26605"]
  # List of peer IDs to keep private (will not be gossiped to other peers)
  private_peer_ids = ["<protected-node-id>"]

```
protected node:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<sentry-node-id>@<sentry-node-ip>:26605"]
```


