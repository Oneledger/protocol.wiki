## Summary
This document explains how to download and setup a OneLedger node for the Kainos Mainnet.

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
wget https://raw.githubusercontent.com/Oneledger/kainos-genesis/blob/master/v0.14.0/genesis.json
wget https://raw.githubusercontent.com/Oneledger/kainos-genesis/blob/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```
6. Run the nodes
```
olfullnode node --root ./ 
# if you configured OLDATA="the folder where the node should be running at"
wget https://raw.githubusercontent.com/Oneledger/kainos-genesis/blob/master/v0.14.0/start.sh
./start.sh

```
ps: make sure $GOPATH/bin is in your executable $PATH


### Download Released Binary 
1. Download the binary
```
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olfullnode
chmod +x olclient
chmod +x olfullnode
```
and then put these binary to under any place of your executable $PATH

2. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 836def56a53e6b80e92e3d311e859c68  olfullnode
```
```
md5sum olclient 
```
should get 
```
 1450d4564a53b054afdd1f1ef1fe52b1  olclient
```

3. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/blob/master/v0.14.0/genesis.json
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/blob/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

4. Run the nodes
```
olfullnode node --root ./ 
```
or 
```
# if you configured OLDATA="the folder where the node should be running at"
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/start.sh
./start.sh

```

### Docker Image
TBA