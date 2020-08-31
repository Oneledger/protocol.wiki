## Summary
This document explains how to download and setup a OneLedger node for the Chronos Testnet.

## Download and Installation Instructions
There are 3 ways to setup OneLedger node: 

1. [Build Source Code](#build-source-code)
2. [GCP Marketplace Image](#gcp-marketplace-image)
3. [Docker Image](#docker-image)

### Build source code
This document is draft based on Ubuntu 18.04,
1. Install golang v0.13+ following [instruction](https://golang.org/doc/install)
2. Install libraries
```
sudo apt-get install libleveldb-dev libsnappy-dev
```
3. Download the binary
```
wget https://github.com/Oneledger/protocol/releases/download/v0.14.4/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.14.4/olfullnode
chmod +x olclient
chmod +x olfullnode
```
and then put these binary to under any place of your executable $PATH (Example: /usr/local/bin)

4. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 cbc53c197702abbed74a5ded447a5ff1  olfullnode
```
```
md5sum olclient 
```
should get 
```
 ff69ae86aa934320977eeac1f2816917  olclient
```

5. Initialize the node 
```
export OLDATA="any place that you want to run the fullnode"
cd $OLDATA
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/genesis.json
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```
### P2P configuration
Configure your "config.toml" file to make the network more stable and protect your nodes.

6. if you want your node to be connectable by others through p2p

```
  # Main address for P2P connections
  p2p_address = "tcp://<your-internal-ip>:26605"
  # Address to advertise for incoming peers to connect to
  external_p2p_address = "tcp://<your-external-ip>:26605"

```

7. if you want to hide one node with a sentry node.

get node id with
```
olfullnode show_node_id --ip
```
you will get id like 
```
3c498d34846159daa9fcf265d8a3f4dcd46641d1@127.0.0.1:26605 
```

configure the sentry and protected node like following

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
8. Run the nodes
```
olfullnode node --root ./ 
```
or

8. Run the node in background creating systemd service file:
   
   (Assuming "olfullnode" binary is located in $PATH **/usr/local/bin**. To append the fullnode log check the path where you run the fullnode.)
```
cd /etc/systemd/system
vim olfullnode.service (Add below content)

[Unit]
Description=olfullnode
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
#User=alertmanager
#Group=alertmanager
ExecStart=/usr/local/bin/olfullnode node --root /PATH/TO/OLDATA > /PATH/TO/OLDATA/fullnode.log &

#Restart=on-failure

[Install]
WantedBy=multi-user.target

```
Enable the service file

```
sudo systemctl enable olfullnode.service
```
start the service file and check the status

```
sudo service olfullnode start
sudo service olfullnode status
```

### GCP Marketplace Image

1. Run a node on Google Cloud Marketplace now by clicking [here](https://console.cloud.google.com/marketplace/details/chronos-225820/olfullnode?q=blockchain%20oneledger&id=9a005cb4-ca77-4e72-93d2-71eff0e29d53)

2. Deploy OneLedger chronos Testnet Fullnode

```
* Choose the name from your OneLedger instance 
* Choose a machine type with at least 7.5GB of RAM; GCP charges you only based on the number of cores you choose, we recommend using 2 vCPUs
* You can keep all other fields set to the default values
* Click Deploy
```

3. Now you are up and running. Click on SSH to run your node.

4. Once the SSH Client is launched 

```
cd /opt/.olfullnode
sudo mv genesis.json /opt/.olfullnode/data
cd data
sudo olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./
```
start the service file and check the status

```
cd /opt/.olfullnode/data
sudo service olfullnode start
sudo olfullnode status
```

### Docker Image

1. Install docker in your machine.

```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"
sudo apt-get update
sudo apt-get install docker-ce
```

2. Now pull chronos Fullnode docker image from dockerhub.

```
docker pull oneledgertech/chronos
```

3. List out docker images

```
docker images
```

4. Now run the docker image to start chronos Fullnode inside a docker container.
 
```
docker run -d -p 8000:80 "image-id" (Use available port)
```

5. List out docker container where our chronos image is running

```
docker ps 
```

6. Now connect to docker container

```
docker exec -it "Container-id" bash

cd /home/node/go/data
```



