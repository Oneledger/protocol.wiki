## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Mainnet **If you are running node through DOCKER**.

## Backup your credentials
Follow [this](https://github.com/Oneledger/protocol/wiki/Backup-your-keys-v0.16.3(Docker-version))

## Shutdown the docker container
Check the running docker containers:
```
sudo docker ps
```
You will see similar to below:
```
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                                                              NAMES
fba51ae2e889        e29e7560b874            "/usr/local/bin/full…"   20 minutes ago      Up 20 minutes       0.0.0.0:8000->80/tcp                                               happy_cray
```

Now shutdown the container, use the CONTAINER_ID from last step
```
sudo docker stop CONTAINER_ID
```
## Check if docker container is shutdown
```
sudo docker ps
```
result in last step should gone


## Remove old docker container and image
**Make sure you have done the previous backup step before doing this!**
```
sudo docker container ls -a
```
You will see similar to below:
```
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS                            PORTS                                                              NAMES
4c448a7bae66        e29e7560b874            "/usr/local/bin/full…"   25 minutes ago      Exited (137) About a minute ago                                                                      keen_antonelli
```
Remove the old container, CONTAINER_ID is from result above
```
sudo docker container rm CONTAINER_ID
```
And remove the old image, IMAGE_ID is from same result above
```
sudo docker image rm IMAGE_ID
```

## Get the latest version of docker image

```
sudo docker pull oneledgertech/mainnet:v0.18.13
```
List out docker images
```
sudo docker images
```
The result will be similar to the below
```
REPOSITORY              TAG                  IMAGE ID            CREATED             SIZE
oneledgertech/mainnet   v0.18.13             e20d8d1abd0a        20 hours ago        971MB
```


## Prepare the node
1. You have already backed up $OLDATA directory, keep it in a secure place

2. Go into `$OLDATA` in host machine
```
cd $OLDATA
ls
```
You should see similar as below:
```
config.toml  consensus  consensus.log  nodedata
```
3. Now get the new genesis by running below command

```
sudo rm $OLDATA/consensus/config/genesis.json && wget https://raw.githubusercontent.com/Oneledger/mainnet-genesis/master/genesis.json -O $OLDATA/consensus/config/genesis.json
```

4. Start the node use IMAGE_ID and PATH_TO_MY_NODE_FOLDER (Ex: $OLDATA) from previous steps
```
sudo docker run -d -p 8000:80 -v PATH_TO_MY_NODE_FOLDER:/home/node/go/data IMAGE_ID (Image id should be the Latest docker image oneledgertech/mainnet:v0.18.13 )
```
5. List out docker container where our mainnet image is running
```
sudo docker ps 
```
The result will be similar to the below
```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
774007e59835        e20d8d1abd0a        "/usr/local/bin/full…"   9 seconds ago       Up 7 seconds        0.0.0.0:8000->80/tcp adoring_mendel
```
6. Now connect to docker container, CONTAINER_ID can be found in the result above
```
sudo docker exec -it CONTAINER_ID bash
```
7. Go to node folder inside container and check fullnode status
```
cd $OLDATA
olfullnode status
```

the result will be similar to below(ip and ports may be different, we are looking for `Looks all good`)
```
2020/12/09 14:39:42 Profiling listen to: [::]:32883
RPC Port: 26604 on 10.142.0.3  ✓
P2P Port: 26605 on 10.142.0.3  ✓
SDK Port: 26606 on 10.142.0.3  ✓
✓ Looks all good ✓
```

Validate node status

Go to [Mainnet explorer](https://mainnet-explorer.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to kratos current height, wait until two heights are same or with only 1~2 block difference

⚠️**Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**
