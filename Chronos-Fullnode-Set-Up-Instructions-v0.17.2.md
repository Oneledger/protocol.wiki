## Summary
This document explains how to download and setup a OneLedger Fullnode for the chronos Testnet.


## Download and Installation Instructions
There are 3 ways to setup OneLedger chronos Fullnode: 

1. [Setup using binaries](#setup-using-binaries)
2. [GCP Marketplace Image](#gcp-marketplace-image)
3. [Docker Image](#docker-image)

### Setup using binaries
This document is drafted based on Ubuntu 18.04,
1. Download the binaries
```
wget https://github.com/Oneledger/protocol/releases/download/v0.17.2/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.17.2/olfullnode
chmod +x olclient
chmod +x olfullnode
```

2. Check the executable path
```
echo $PATH
```
- if you want to add any preferred path into the executable path:

  Add this line at the beginning of `/home/YourUserName/.bashrc`:
  ```
  export PATH=$PATH:YourPreferredPath
  ```
  And source it:
  ```
  source /home/YourUserName/.bashrc
  ```
put these binaries under any place of your executable $PATH

3. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 8b1777d0ce66303ae1ae420a9dfa2953  olfullnode
```
```
md5sum olclient 
```
should get 
```
 15432371f5466d3e5a0746ddfeb9e95c  olclient
```

4. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/genesis.json
wget https://raw.githubusercontent.com/Oneledger/chronos-genesis/master/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

5. P2P configuration

Configure your `config.toml` file
This will let your node to be connectable by others through p2p

```
# Main address for P2P connections
p2p_address = "tcp://<your-internal-ip>:26601"
# Address to advertise for incoming peers to connect to
external_p2p_address = "tcp://<your-external-ip>:26601"
```

 
6. Run the node

There are two ways to do this, either of them works
  - Directly run the node
    ```
    olfullnode node --root ./ 
    ```
  - Or you can run the node in background by creating systemd service file
    - Replace `/PATH/TO/olfullnode` with the actual absolute path of olfullnode binary, this path should be a literate one, without any environment variables.
    - Replace `/PATH/TO/OLDATA` with the actual absolute path of OLDATA(where you want to run the fullnode, should already have been set up when initializing the node), this path should be a literate one, without any environment variables.
    ```
    cd /etc/systemd/system
    sudo vim olfullnode.service (Add below content)

    [Unit]
    Description=olfullnode
    Wants=network-online.target
    After=network-online.target

    [Service]
    Type=simple
    #User=alertmanager
    #Group=alertmanager
    ExecStart=/PATH/TO/olfullnode node --root /PATH/TO/OLDATA > /PATH/TO/OLDATA/fullnode.log &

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
#### optional setting: to make the network more stable and protect your nodes
> Sentry Node is a type of fullnode, it can do whatever a fullnode does.

> Sentry Node is used to isolate your nodes from the public. Your nodes only establishes private connections to the sentry node and it connects to the rest of the network.

> By doing this, Sentry Node protects our nodes from being attacked. One of the most common attack vectors is DDOS. Sentry Nodes can mitigate those attacks.

If you want to hide one node with a sentry node(You will need at least two nodes running on different machines to preform following procedures, one acts as sentry node, the other one is the node you want to protect)

Follow steps from 1 to 4 above, then follow the steps below:

get node id with
```
olfullnode show_node_id --ip
```
you will get id like 
```
3c498d34846159daa9fcf265d8a3f4dcd46641d1@127.0.0.1:26601
```

configure the sentry and protected node like following

In the `config.toml` of sentry node:

```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<protected-node-id>@<protected-node-ip>:26601"]
  # List of peer IDs to keep private (will not be gossiped to other peers)
  private_peer_ids = ["<protected-node-id>"]
```

In the `config.toml` of protected node:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<sentry-node-id>@<sentry-node-ip>:26601"]
```

After configuration is done, run the nodes as introduced in step 6 above.

### GCP Marketplace Image

1. Run a node on Google Cloud Marketplace now by clicking [here](https://console.cloud.google.com/marketplace/details/chronos-225820/olfullnode?q=blockchain%20chronos&id=9a005cb4-ca77-4e72-93d2-71eff0e29d53&project=chronos-225820)

2. Deploy OneLedger chronos Testnet Fullnode

```
* Choose the name from your OneLedger instance 
* Choose a machine type with suggested configurations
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
docker pull oneledgertech/chronos:v0.17.2
```

3. List out docker images

```
docker images
```
The result will be similar to the below
```
REPOSITORY             TAG                 IMAGE ID            CREATED             SIZE
oneledgertech/chronos  v0.17.2             e20d8d1abd0a        20 hours ago        971MB
```

4. Now run the docker image to start chronos Fullnode inside a docker container, "image-id" can be found in the above result
 
```
docker run -d -p 8000:80 "image-id" (Use available port)
```

5. List out docker container where our chronos image is running

```
docker ps 
```
The result will be similar to the below

```
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS            PORTS                 NAMES
524a3351778f        chronos:v0.17.2         "/bin/bash"              1 min ago           Up 1 min          0.0.0.0:80->8080/tcp  chronos
```

6. Now connect to docker container, "Container-id" can be found in the above result

```
docker exec -it "Container-id" bash

cd /home/node/go/data
```

7. Validate node status

- Go to [chronos explorer](https://chronos.oneledger.network), check out the current block height
- Use `olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to chronos current height, wait until two heights are same or with only 1~2 block difference


