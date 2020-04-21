## Summary
This document explains how to download and setup a OneLedger node for the Kainos Mainnet.

## Download and Installation Instructions
There are 3 ways to setup OneLedger node: 

1. [Build Source Code](https://github.com/Oneledger/protocol/wiki/Kainos-Set-Up-Instructions-v0.14.0#build-source-code)
2. [Download Released Binary](https://github.com/Oneledger/protocol/wiki/Kainos-Set-Up-Instructions-v0.14.0#build-source-code)
3. [Docker Image](https://github.com/Oneledger/protocol/wiki/Kainos-Set-Up-Instructions-v0.14.0#docker-image)

### Build source code
This document is draft based on Ubuntu 18.04,
1. Install golang v0.13+ following [instruction](https://golang.org/doc/install)
2. Clone OneLedger protocol repo 
```
git clone "https://github.com/Oneledger/protocol.git"
```
3. build the binary 
```
cd protocol
export GO111MODULE=on && make update && make install_c
```
4. Initialize the node 
```
cd $OLDATA # replace $OLDATA to any place that you want to run the node.
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/genesis.json
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```
5. Run the nodes
```
olfullnode node --root ./ 
# if you configured OLDATA="the folder where the node should be running at"
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/start.sh
./start.sh

```
ps: make sure $GOPATH/bin is in your executable $PATH


### Download Released Binary 
1. Download the binary
```
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.14.0/olfullnode
```
and then put these binary to under any place of your executable $PATH

2. Initialize the node 
```
cd $OLDATA # replace $OLDATA to any place that you want to run the node.
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/genesis.json
wget github.com/Oneledger/kainos-genesis/blob/master/v0.14.0/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```
5. Run the nodes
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