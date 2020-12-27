## Summary
This document explains how to download and setup a OneLedger Fullnode for the Kratos Mainnet.


## Download and Installation Instructions
There are 3 ways to setup OneLedger kratos Fullnode: 

1. [Setup using binaries](#setup-using-binaries)
2. [GCP Marketplace Image](#gcp-marketplace-image)
3. [Docker Image](#docker-image)

### Setup using binaries
This document is drafted based on Ubuntu 18.04,
1. Set timezone to UTC
```
sudo timedatectl set-timezone UTC
```
2. Download the binaries
```
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olfullnode
chmod +x olclient
chmod +x olfullnode
```

3. Check the executable path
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

4. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 9618d6b48d6e34406f7532bea2c80708  olfullnode
```
```
md5sum olclient 
```
should get 
```
 deeba93c41194645f387eda3576e02e5  olclient
```

5. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

6. P2P configuration

Configure your `config.toml` file
This will let your node to be connectable by others through p2p

```
# Main address for P2P connections
p2p_address = "tcp://<your-internal-ip>:26601"
# Address to advertise for incoming peers to connect to
external_p2p_address = "tcp://<your-external-ip>:26601"
```

 
7. Run the node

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
    ExecStart=/PATH/TO/olfullnode node --root /PATH/TO/OLDATA >> /PATH/TO/OLDATA/fullnode.log &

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
8. Validate node status

- Go to [kratos explorer](https://kratos.oneledger.network), check out the current block height
- Use `olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to kratos current height, wait until two heights are same or with only 1~2 block difference

**⚠️Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**


***


#### Optional setting: To protect your nodes from direct external traffic

> If you want to hide the full node from external traffic, you can do that with a sentry node(You will need at least two nodes running on different machines to perform following procedures, one acts as sentry node, the other one is the fullnode you want to protect)

> Your nodes only establish private connections to the sentry node and the sentry node connects to the outside world.


To set up the Sentry node, follow steps from 1 to 5 above, then follow the steps below:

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

In the `config.toml` of protected fullnode:
```
  # List of peers to maintain a persistent connection to
  persistent_peers = ["<sentry-node-id>@<sentry-node-ip>:26601"]
```

After configuration is done, run the nodes as introduced in step 7 and 8 above.


***


### GCP Marketplace Image

1. Run a node on Google Cloud Marketplace now by clicking [here](https://console.cloud.google.com/marketplace/details/chronos-225820/oneledger-mainnet-kratos-node?q=oneledger&id=089656f4-5edb-4c56-8628-9b1839f5b1ba)

2. Deploy OneLedger Kratos Mainnet Fullnode

```
* Choose the name from your OneLedger instance 
* Choose a machine type with suggested configurations
* You can keep all other fields set to the default values
* Click Deploy
```

3. Now you are up and running. Click on SSH to run your node.

4. Check the Fullnode service and check the status

```
cd $OLDATA
```

```
sudo olfullnode status
```
the result should be similar to below:
```
2020/12/14 20:05:31 Profiling listen to: [::]:41721
RPC Port: 26604 on 10.168.0.5  ✓
P2P Port: 26605 on 10.168.0.5  ✓
SDK Port: 26606 on 10.168.0.5  ✓
✓ Looks all good ✓
```

5. Validate node status

- Go to [kratos explorer](https://kratos.oneledger.network), check out the current block height
- Use `sudo olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to kratos current height, wait until two heights are same or with only 1~2 block difference

**⚠️Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**

6. Check your node name
The node name is setup automatically, to see your node name:
```
cat config.toml | grep node_name
```

you will see similar to below:
```
node_name = "xxx"
```

***


### Docker Image

1. Set timezone to UTC
```
sudo timedatectl set-timezone UTC
```

2. Install docker in your machine.

```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"
sudo apt-get update
sudo apt-get install docker-ce
```

3. Now pull Kratos Fullnode docker image from dockerhub.

```
sudo docker pull oneledgertech/kratos:v0.16.3
```

4. List out docker images

```
sudo docker images
```
The result will be similar to the below
```
REPOSITORY             TAG                 IMAGE ID            CREATED             SIZE
oneledgertech/kratos   v0.16.3             e20d8d1abd0a        20 hours ago        971MB
```

5. Choose a folder on host machine to store node data, and run the docker image to start kratos Fullnode inside a docker container, IMAGE_ID can be found in the above result, use available port(in this case we are using 8000 port)

Choose any folder u want to store node data: PATH_TO_MY_NODE_FOLDER

**Make sure there is no special character in name/path of this folder**

And give permission to that folder:
```
sudo chmod 777 PATH_TO_MY_NODE_FOLDER
```

Add PATH_TO_MY_NODE_FOLDER to environment variable as `$OLDATA`:

add `export OLDATA=PATH_TO_MY_NODE_FOLDER` to the end of `~/.bashrc`
```
source ~/.bashrc
```

Start fullnode:
```
sudo docker run -d -p 8000:80 -v PATH_TO_MY_NODE_FOLDER:/home/node/go/data IMAGE_ID
```


6. List out docker container where our kratos image is running

```
sudo docker ps 
```
The result will be similar to the below

```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
774007e59835        e20d8d1abd0a        "/usr/local/bin/full…"   9 seconds ago       Up 7 seconds        0.0.0.0:8000->80/tcp adoring_mendel
```

7. Now connect to docker container, CONTAINER_ID can be found in the above result

```
sudo docker exec -it CONTAINER_ID bash

cd /home/node/go/data
```

8. Validate node status

- Go to [kratos explorer](https://kratos.oneledger.network), check out the current block height
- Use `olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to kratos current height, wait until two heights are same or with only 1~2 block difference

**⚠️Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**



