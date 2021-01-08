## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Kratos Mainnet.

> ⚠️⚠️⚠️This documentation only applies to anyone who has recently updated/setup their node since December 8th 2020, if this doesn't apply to you, please follow: [Instructions-to-update-Kratos-to-v0.16.3](https://github.com/Oneledger/protocol/wiki/Instructions-to-update-Kratos-to-v0.16.3)

> **If you run your node through docker**, follow [this](https://github.com/Oneledger/protocol/wiki/Instructions-to-update-Kratos-to-v0.16.3-minor-update-for-docker).

## Kill olfullnode Process and take Backup
For instructions please follow this [link](https://github.com/Oneledger/protocol/wiki/How-to-Kill-the-Olfullnode-Process-and-Backup-Credentials-v0.16.3)

## Check if olfullnode process is killed

```
ps aux | grep olfullnode
```
the correct result should be similar to the below with one result only:
![](https://i.imgur.com/cAszU6U.png)

if the result is similar to the below that has `...olfullnode node...` in the result, you need to follow link above to kill the olfullnode process:
![](https://i.imgur.com/8G86khx.png)

## Clean the old data
1. Go to your node folder, `$OLDATA` should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $OLDATA
```

2. Clean the old data
> If your node is running in GCP image, please add `sudo` before `chmod`, `mv`, `wget`, `./olclean.sh`, `rm`

```
cd $OLDATA
```

```
ls
```

if there is any file ends with `sh` listed here like `olclean.sh` or `olcheck.sh` or `olcreate.sh`

  - run `rm *.sh`

and get the files

```
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olclean.sh
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olcheck.sh
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/priv_validator_state.json
```
and run
```
ls
```
the files `olclean.sh`, `olcheck.sh` and `priv_validator_state.json` will appear in the folder

```
config.toml  consensus  consensus.log  nodedata  olcheck.sh  olclean.sh  priv_validator_state.json
```

```
chmod +x olclean.sh
chmod +x olcheck.sh
```

```
./olclean.sh
```

```
mv priv_validator_state.json consensus/data
```

3. Get the genesis file to your node folder.

> If your node is running in GCP image, please add `sudo` before `wget` and `mv`

```
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
```

```
mv genesis.json consensus/config
```

## Check before update
1. Check the binary version
> If your node is running in GCP image, please add `sudo` before `olfullnode`
```
olfullnode version
```
the result should be exactly same as below:
```
Protocol version: v0.16.3-kratos+Protocol
Olfullnode version: v0.16.3-kratos+Fullnode
```

2. Final check before start the node
> If your node is running in GCP image, please add `sudo` before `./olcheck.sh` and `rm`
```
cd $OLDATA
```

```
./olcheck.sh
```

the result should be similar to below:

note that the version(v0.16.3) and md5 should be exactly same
![](https://i.imgur.com/UvK0qSU.png)

```
rm *.sh
```

## Start the node
> If your node is running in GCP image, please add `sudo` before `service` and `olfullnode`

1. Now start the olfullnode and check the process.

```
cd $OLDATA
service olfullnode start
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

2. Validate node status
> If your node is running in GCP image, please add `sudo` before `olclient`

Go to [kratos explorer](https://kratos.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

⚠️**Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**


## If you are a validator, please follow this step
### Validate validator status
> If your node is running in GCP image, please add `sudo` before `olclient`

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

1. Recreate account to send release command
> If your node is running in GCP image, please add `sudo` before `olclient`, `wget`, `chmod` and `./olcreate.sh`
```
cd $OLDATA
```

```
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/olcreate.sh
```

```
chmod +x olcreate.sh
```

and run the script

```
./olcreate.sh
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
> If your node is running in GCP image, please add `sudo` before `olclient`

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