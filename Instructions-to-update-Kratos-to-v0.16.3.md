## Summary
This document explains how to update and setup an existing OneLedger node to latest version for the Kratos Mainnet.

**If you run your node through docker**, follow [this](https://github.com/Oneledger/protocol/wiki/Instructions-to-update-Kratos-to-v0.16.3(Docker-version)).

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
if there is any result, follow this step 4 again with the path in the result, until this `which olfullnode` shows no result.

## Get the latest version of binary files
1. Get binary files.

we are still in the same folder as in last step

> If your node is running in GCP image, please add `sudo` before `wget` and `chmod`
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
the result will contain all files in this folder, we are looking for `olfullnode` and `olclient`, they should be among the files, and the marked field should be exactly same:

![](https://i.imgur.com/W7jWhfk.png)

2. Check the md5 of the binaries
```
md5sum olfullnode
```
the result should be exactly same as: 
```
9618d6b48d6e34406f7532bea2c80708  olfullnode
```
and check the other one
```
md5sum olclient
```
the result should be exactly same as: 
```
deeba93c41194645f387eda3576e02e5  olclient
```

3. Check the binary version
> If your node is running in GCP image, please add `sudo` before `olfullnode`
```
olfullnode version
```
the result should be exactly same as below:
```
Protocol version: v0.16.3-kratos+Protocol
Olfullnode version: v0.16.3-kratos+Fullnode
```

4. And do a final check before start the node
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