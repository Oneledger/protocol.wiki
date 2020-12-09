## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Kratos Mainnet.


## Kill olfullnode Process and take Backup
For instructions please follow this [link](https://github.com/Oneledger/protocol/wiki/How-to-Kill-the-Olfullnode-Process-and-Backup-Credentials-v0.16.3)


## Clean the old data
1. Go to your node folder, `$OLDATA` should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $OLDATA
```

2. Clean the old data just following below commands one by one.

> If your node is running in GCP image or Docker, please add `sudo` before `rm` and `cat`

```
rm -f genesis.json

rm -rf nodedata/*.db

rm -rf consensus/data/*.db

rm -rf consensus/data/cs.wal

rm -f *.log
```
let's check what current folder looks like:
```
ls
```
the result should be exact same as below:
```
config.toml  consensus  nodedata
```
then go to this folder
```
cd consensus/data/
```

```
sudo chmod 777 priv_validator_state.json
```

and run the command below(copy the whole thing from `cat` to the bottom `EOF`)

```
cat > priv_validator_state.json <<EOF
{
  "height": "0",
  "round": "0",
  "step": 0
}
EOF
```
and check if the change is made:
```
cat priv_validator_state.json
```
the result should be exact same as below:
```
{
  "height": "0",
  "round": "0",
  "step": 0
}
```

3. Get the genesis file to your node folder.

> If your node is running in GCP image or Docker, please add `sudo` before `wget`

```
cd $OLDATA
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
```

4. Now delete the old binary files

```
which olfullnode
```
the result will be similar to below:
```
/SOME_PATH/olfullnode
```
go to your binary folder
```
cd /SOME_PATH
```

Run below commands to remove old binary files.

> If your node is running in GCP image or Docker, please add `sudo` before `rm`

```
rm olfullnode
rm olclient
```

and check the result:
```
ls | grep olfullnode
ls | grep olclient
```
both commands should have no result like below:

![](https://i.imgur.com/dM18979.png)

## Get the latest version of binary files and start fullnode
1. Get the latest version binary files.

todo same folder

> If your node is running in GCP image or Docker, please add `sudo` before `wget` and `chmod`
```
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olfullnode
chmod +x olclient
chmod +x olfullnode
```
let's check the result:
```
ls -l
```
the result will contain all files in this folder, we are looking for `olfullnode` and `olclient`, they should be among the files, and the marked field should be exact same:

![](https://i.imgur.com/W7jWhfk.png)

2. Check the md5 of the binaries
```
md5sum olfullnode
```
the result should be exact same as: 
```
9618d6b48d6e34406f7532bea2c80708  olfullnode
```
and check the other one
```
md5sum olclient
```
the result should be exact same as: 
```
deeba93c41194645f387eda3576e02e5  olclient
```

3. Check the binary version
```
olfullnode version
```
the result should be exact same as below:
```
Protocol version: v0.16.3-kratos+Protocol
Olfullnode version: v0.16.3-kratos+Fullnode
```

4. Now start the olfullnode and check the process.

```
cd $OLDATA
sudo service olfullnode start
sudo olfullnode status
```
the result will be similar to below(ip and ports may be different, we are looking for `Looks all good`)
```
2020/12/09 14:39:42 Profiling listen to: [::]:32883
RPC Port: 26604 on 10.142.0.3  ✓
P2P Port: 26605 on 10.142.0.3  ✓
SDK Port: 26606 on 10.142.0.3  ✓
✓ Looks all good ✓
```

5. Validate node status
> If your node is running in GCP image or Docker, please add `sudo` before `olclient`

Go to [kratos explorer](https://kratos.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

⚠️Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!

6. Validate validator status(if you are a validator, please follow this step)
> If your node is running in GCP image or Docker, please add `sudo` before `olclient`

find your node in the list of validators from the result of last step

for example, it should looks like this:
```
Active true
Frozen false
Address 0ltxxx...
StakeAddress 0lteyyy...
Power YOUR_POWER
Name YOUR_NAME
Staking YOUR_STAKING
```
make sure the `Active` is true, and `Frozen` is false

if `Frozen` is True:
    run release command:
    ```
    
    ```
