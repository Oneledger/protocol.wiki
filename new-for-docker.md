## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Kratos Mainnet **If you are running node through DOCKER**.


## Shutdown the docker container
Check the running docker containers:
```
sudo docker ps
```
You will see similar to below:
![](https://i.imgur.com/qIMTSjS.png)

Now shutdown the container, use the CONTAINER_ID from last step
```
sudo docker stop CONTAINER_ID
```
## Check if docker container is shutdown
```
sudo docker ps
```
result showed in last step should gone


## Clean the old data
1. Go to your node folder, this is set in  [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3) and should already tagged as `$OLDATA`

```
cd $OLDATA
ls
```

You should see similar to below:
```
config.toml  consensus  consensus.log  nodedata
```

2. Clean the old data

```
ls
```

if there is any file ends with `sh` listed here like `olclean.sh` or `olcreate.sh`

  - run `sudo rm *.sh`

and get the files

```
sudo wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olclean.sh
sudo wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/priv_validator_state.json
```
and run
```
ls
```
the files `olclean.sh` and `priv_validator_state.json` will appear in the folder

```
config.toml  consensus  consensus.log  nodedata olclean.sh  priv_validator_state.json
```

```
sudo chmod +x olclean.sh
```

```
sudo ./olclean.sh
```

```
sudo mv priv_validator_state.json consensus/data
```

And delete the script

```
sudo rm *.sh
```

## Remove old docker container and image
**Make sure you have done the backup procedure before doing this!**
```
sudo docker container ls -a
```
You will see similar to below:
```
CONTAINER ID        IMAGE                   COMMAND                  CREATED             STATUS                            PORTS                                                              NAMES
4c448a7bae66        e29e7560b874            "/usr/local/bin/full…"   25 minutes ago      Exited (137) About a minute ago                                                                      keen_antonelli
```
Remove the old container
```
sudo docker container rm 4c448a7bae66
```
And remove the old image
```
sudo docker image rm e29e7560b874
```

## Get the latest version of docker image

```
sudo docker pull oneledgertech/kratos:v0.16.3
```
List out docker images
```
sudo docker images
```
The result will be similar to the below
```
REPOSITORY             TAG                 IMAGE ID            CREATED             SIZE
oneledgertech/kratos   v0.16.3             e20d8d1abd0a        20 hours ago        971MB
```


## Start the node

Get the node folder path as PATH_TO_MY_NODE_FOLDER
```
cd $OLDATA
pwd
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
Now connect to docker container, CONTAINER_ID can be found in the above result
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