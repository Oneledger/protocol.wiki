## Summary
This document explains how to update and setup an existing OneLedger Fullnode to latest version for the Kratos Mainnet.


## Kill olfullnode Process and take Backup
For instructions please follow this [link](https://github.com/Oneledger/protocol/wiki/How-to-Kill-the-Olfullnode-Process-and-Backup-Credentials-v0.16.3)


## Clean the old data
1. Go to your node folder, `$OLDATA` should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $OLDATA
```

2. Clean the old data just following below commands one by one.

```
rm genesis.json

rm -rf nodedata/*.db

rm -rf consensus/data/*.db

rm -rf consensus/data/cs.wal

rm consensus.log

rm fullnode.log

cd consensus/data/
```

also the command below(copy everything from `cat` to `EOF`)

```
cat > priv_validator_state.json <<EOF
{
  "height": "0",
  "round": "0",
  "step": 0
}
EOF
```

3. Get the genesis file to your node folder.

```
cd $OLDATA
wget https://raw.githubusercontent.com/Oneledger/kratos-genesis/master/genesis.json
```

4. Now delete the old binary files, go to your binary folder, $PATH should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $PATH
```

5. Run below commands to remove old binary files.

```
- rm olfullnode
- rm olclient
```

6. Get the latest version binary files.

```
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olclient
wget https://github.com/Oneledger/protocol/releases/download/v0.16.3/olfullnode
chmod +x olclient
chmod +x olfullnode
```

7. Now start the olfullnode and check the process.

```
cd $OLDATA
sudo service olfullnode start
sudo service olfullnode status
```


