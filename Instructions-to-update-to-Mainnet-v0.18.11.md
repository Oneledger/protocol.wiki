## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Mainnet.

**If you run your node through docker**, follow [this](https://github.com/Oneledger/protocol/wiki/Instructions-to-update-to-Mainnet-v0.18.11(Docker-version)).

## Before update please kill olfullnode(v0.16.3) and take backup
Please follow [this](https://github.com/Oneledger/protocol/wiki/How-to-Kill-the-Olfullnode-Process-and-Backup-Credentials-v0.16.3)

## Get the new genesis

```
cd $OLDATA/consensus/config

rm genesis.json
```

2. Get the genesis file.

> If your node is running in GCP image, please add `sudo` before `wget`

```
wget https://raw.githubusercontent.com/Oneledger/mainnet-genesis/master/genesis.json
```

3. Now delete the old binary files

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

and check the result:
```
ls | grep olfullnode
ls | grep olclient
```
both commands should have no result like below:

![](https://i.imgur.com/dM18979.png)

and try again to see if there is any remaining binary to be removed:
```
which olfullnode
```
if there is any result, follow this step 3 again with the path in the result, until this `which olfullnode` shows no result.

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
let's check the result:
```
ls -l
```
the result will contain all files in this folder, we are looking for `olfullnode` and `olclient`, they should be among the files, and the marked field should be exactly same:

![](https://i.imgur.com/W7jWhfk.png)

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
> If your node is running in your local machine

1. You can start the node directly
```
sudo olfullnode node --root $OLDATA >> $OLDATA/fullnode.log &
```

> If your node is running in GCP image, please add `sudo` before `service` and `olfullnode` and run the node in background

```
If "fullnode.service" already exist in "/etc/systemd/system" directory skip the below steps and go to step 9
```

1. Now run the olfullnode in the background by creating systemd service file.

```
cd /etc/systemd/system
```
2. First run "which olfullnode" result will be "**/SOME_PATH/olfullnode**", Keep the result copied over to a notepad.

3. Now run "which $OLDATA" you will get "**/SOME_PATH/**", Keep the result copied over to a notepad.

4. Now create the service file.

```
sudo vim fullnode.service
```
5. Now press "i" it will go to insert mode. (add below content)

```
    [Unit]
    Description=fullnode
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

6. Replace `/PATH/TO/olfullnode` with "**/SOME_PATH/olfullnode**" and Replace `/PATH/TO/OLDATA` with "**/SOME_PATH/**" in the above file.

7. press "Esc" , now press ":wq!" to save your file.

8. Enable the service file

```
sudo systemctl enable fullnode.service
```

9. start the service file and check the process.
```
cd $OLDATA
sudo service fullnode start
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

3. Validate node status
> If your node is running in GCP image, please add `sudo` before `olclient`

Go to [Mainnet explorer](https://mainnet-explorer.oneledger.network/), check out the current block height

Use `olclient validatorset` command to see the block height showing on this node

⚠️**Make sure these two heights are same or with only 1~2 block difference before you send Mainnet OLT token to any account on this node!**
