## Summary
This document explains how to download and setup a OneLedger Fullnode for the Kratos Mainnet.


## Download and Installation Instructions
There are 3 ways to setup OneLedger kratos Fullnode: 

1. [Setup using binaries](#setup-using-binaries)
2. [GCP Marketplace Image](#gcp-marketplace-image)
3. [Docker Image](#docker-image)

### Setup using binaries
This document is drafted based on Ubuntu 18.04,
1. Download the binaries
```
wget https://github.com/Oneledger/protocol/releases/download/v0.15.2/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.15.2/olfullnode
chmod +x olclient
chmod +x olfullnode
```

2. Check the executable path
```
echo $PATH
```
put these binaries under any place of your executable $PATH

3. Verify the binary md5 
```
md5sum olfullnode 
```
should get
```
 19471656d433a2e79a1879282424338a  olfullnode
```
```
md5sum olclient 
```
should get 
```
 bfecfa151f2b13a8abd53a7509dc9b84  olclient
```

4. Initialize the node 
```
export OLDATA="any place that you want to run the node"
cd $OLDATA 
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/config.toml
olfullnode init --genesis genesis.json --node_name "your preferred name" --root ./ 
```

5. P2P configuration
Configure your "config.toml" file to make the network more stable and protect your nodes.

  - if you want your node to be connectable by others through p2p

    ```
    # Main address for P2P connections
    p2p_address = "tcp://<your-internal-ip>:<any-port-for-p2p>"
    # Address to advertise for incoming peers to connect to
    external_p2p_address = "tcp://<your-external-ip>:<any-port-for-p2p>"

    ```

  - if you want to hide one node with a sentry node.

    get node id with
    ```
    olfullnode show_node_id --ip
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
6. Run the node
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

### GCP Marketplace Image

1. Run a node on Google Cloud Marketplace now by clicking [here](https://console.cloud.google.com/marketplace/details/chronos-225820/oneledger-mainnet-kainos-node?q=blockchain%20solution%20platform&id=089656f4-5edb-4c56-8628-9b1839f5b1ba)

2. Deploy OneLedger Kratos Mainnet Fullnode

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

2. Now pull kratos Fullnode docker image from dockerhub.

```
docker pull oneledgertech/kratos
```

3. List out docker images

```
docker images
```

4. Now run the docker image to start kratos Fullnode inside a docker container.
 
```
docker run -d -p 8000:80 "image-id" (Use available port)
```

5. List out docker container where our kratos image is running

```
docker ps 
```

6. Now connect to docker container

```
docker exec -it "Container-id" bash

cd /home/node/go/data
```



