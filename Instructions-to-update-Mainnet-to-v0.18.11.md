## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Mainnet.

**If you run your node through docker**, follow [this](https://github.com/Oneledger/protocol/wiki/Instructions-to-update-to-Frankenstein-Mainnet-v0.18.11(Docker-version)).

## Before update please kill olfullnode(v0.16.3) and take backup
Please follow [this](https://github.com/Oneledger/protocol/wiki/How-to-Kill-the-Olfullnode-Process-and-Backup-Credentials-v0.16.3)

## Get the new genesis

1. Get the genesis file.

> If your node is running in GCP image, please add `sudo` before `wget` and `mv`

```
rm $OLDATA/consensus/config/genesis.json && wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json -O $OLDATA/consensus/config/genesis.json
```

2. Now delete the old binary files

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

> If your node is running in GCP image, please add `sudo` before `rm`

```
rm olfullnode
rm olclient
```

## Get the latest version of binary files
1. Get binary files.

we are still in the same folder as in last step

> If your node is running in GCP image, please add `sudo` before `wget` and `chmod`
```
wget https://github.com/Oneledger/protocol/releases/download/v0.18.11/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.18.11/olfullnode
chmod +x olclient
chmod +x olfullnode
```

2. Check the md5 of the binaries
```
md5sum olfullnode
```
the result should be exactly same as: 
```
41a3a8210a2938c95bf91cf9489be1f7  olfullnode
```
and check the other one
```
md5sum olclient
```
the result should be exactly same as: 
```
e2acde2b1e776a2e09bbc13dd68c0cc9  olclient
```

3. Check the binary version
> If your node is running in GCP image, please add `sudo` before `olfullnode`
```
olfullnode version
```
the result should be exactly same as below:
```
Protocol version: v0.18.11-frankenstein+Protocol
Olfullnode version: v0.18.11-frankenstein+Fullnode
```

## Start the node
> If your node is running in GCP image, please add `sudo` before `service` and `olfullnode`

```
olfullnode node --root $OLDATA >> $OLDATA/fullnode.log &
```

## Validate node status
> If your node is running in GCP image, please add `sudo` before `olclient`

Go to [Mainnet explorer](https://mainnet-explorer.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

⚠️**Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**
