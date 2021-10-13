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
sudo docker pull oneledgertech/frankenstein-mainnet:v0.18.11
```
List out docker images
```
sudo docker images
```
The result will be similar to the below
```
REPOSITORY                           TAG                  IMAGE ID            CREATED             SIZE
oneledgertech/frankenstein-mainnet   v0.18.11             e20d8d1abd0a        20 hours ago        971MB
```


## Prepare the node
1. Choose a folder on host machine to store node data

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

2. Run the docker image to start Mainnet Fullnode inside a docker container, IMAGE_ID can be found in the above result, use available port(in this case we are using 8000 port)
```
sudo docker run -d -p 8000:80 -v PATH_TO_MY_NODE_FOLDER:/home/node/go/data IMAGE_ID
```

Go into `$OLDATA` in host machine
```
cd $OLDATA
ls
```
You should see similar as below:
```
config.toml  consensus  consensus.log  nodedata
```

3. Shutdown the node container
```
sudo docker ps
```
You will see similar to below:
```
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS              PORTS                                                              NAMES
6e998b0454e9        e29e7560b874            "/usr/local/bin/full…"   10 seconds ago      Up 9 seconds        0.0.0.0:8000->80/tcp                                               strange_jackson
```

Shutdown the container, CONTAINER_ID is from result above
```
sudo docker stop CONTAINER_ID
```

And see the result again
```
sudo docker ps
```
The previous result should gone

## Restore the credentials to the node
1. Clean the data
```
cd $OLDATA
```
Get the script and files
```
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olclean-all.sh
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/priv_validator_state.json
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
ls
```
You will have similar result as below:
```
config.toml  consensus  consensus.log  genesis.json  nodedata  olclean-all.sh  priv_validator_state.json
```
Set the permission
```
sudo chmod +x olclean-all.sh
```
Run the script
```
sudo ./olclean-all.sh
```

```
mv priv_validator_state.json consensus/data
mv genesis.json consensus/config
```

```
rm olclean-all.sh
ls
```
You should see result similar to below:
```
config.toml  consensus  nodedata
```

2. Restore the credentials

Go to $OLDATA
```
cd $OLDATA
```
Extract the backuped credentials to this folder:
```
tar -xvf PATH_TO_YOUR_BACKUP_FILE olbackup
cd olbackup
```

The file structure should be like this:
```
├── config
│   ├── addrbook.json
│   ├── genesis.json
│   ├── node_key.json
│   ├── priv_validator_key.json
│   └── priv_validator_key_ecdsa.json
└── keystore
    ├── OL_2020-09-11T17:39:36.888996000EDT_0lt2dfd011ba5e3c8186c76bec7dc09ca04d3d2bd59
    └── ...
```

Restore the credentials
```
cd $OLDATA
rm olbackup/config/genesis.json
mv olbackup/config/* consensus/config
mv olbackup/keystore .
rm -r olbackup
ls
```
Result should be similar to below:
```
config.toml  consensus  keystore  nodedata
```

## Start node with restored credentials

Get the node folder path as PATH_TO_MY_NODE_FOLDER
```
cd $OLDATA
pwd
```
The result is PATH_TO_MY_NODE_FOLDER

Set permission
```
sudo chmod -R 777 PATH_TO_MY_NODE_FOLDER
```

Start the node use IMAGE_ID and PATH_TO_MY_NODE_FOLDER from previous steps
```
sudo docker run -d -p 8000:80 -v PATH_TO_MY_NODE_FOLDER:/home/node/go/data IMAGE_ID
```

List out docker container where our kratos image is running
```
sudo docker ps 
```
The result will be similar to the below
```
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                NAMES
774007e59835        e20d8d1abd0a        "/usr/local/bin/full…"   9 seconds ago       Up 7 seconds        0.0.0.0:8000->80/tcp adoring_mendel
```
Now connect to docker container, CONTAINER_ID can be found in the result above
```
sudo docker exec -it CONTAINER_ID bash
```
Go to node folder inside container and check fullnode status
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

Go to [kratos explorer](https://kratos.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

The node will take some time to catch up to kratos current height, wait until two heights are same or with only 1~2 block difference

⚠️**Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**


## If you are a validator, please follow this step
### Validate validator status

find your node in the list of validators from the result of last step

for example, it should looks like this:
```
Active true
Frozen false
Address 0ltxxx...
StakeAddress 0ltyyy...
Power YOUR_POWER
Name YOUR_NODE_NAME
Staking YOUR_STAKING
```
make sure the `Active` is true, and `Frozen` is false

**If** `Frozen` is **true**, please follow the instruction below:

**All commands below is done inside docker container**

1. Recreate account to send release command

```
cd $OLDATA
```

```
sudo wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olcreate.sh
```

```
sudo chmod +x olcreate.sh
```

and run the script

```
sudo ./olcreate.sh
```
there will be a prompt asking for password, you can choose one for this new account

once it'd done, you will see result similar as below:
```
Successfully added account to secure wallet.
Address for the account is:  0ltaddress
```
check if the address is correct:
```
olclient validatorset
```
find your node in the list:
```
Active false
Frozen true
Address 0ltxxx...
StakeAddress 0ltyyy...
Power YOUR_POWER
Name YOUR_NODE_NAME
Staking YOUR_STAKING
```
make sure `0ltxxx...` from last step is exactly same as `0ltaddress`

2. Release yourself

here `address_without_0lt_prefix` is `xxx...` if previous address we compared is `0ltxxx...`
```
olclient byzantine_fault release --address address_without_0lt_prefix
```
and input your password that just being created

after the transaction being committed, try command below:
```
olclient validatorset
```
you should find your node as below:
```
Active true
Frozen false
Address 0ltxxx...
StakeAddress 0ltyyy...
Power YOUR_POWER
Name YOUR_NODE_NAME
Staking YOUR_STAKING
```
make sure the `Active` is true, and `Frozen` is false