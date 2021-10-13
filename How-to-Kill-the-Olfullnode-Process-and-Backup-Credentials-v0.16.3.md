> This tutorial applies to the below scenario you may find yourself in:

> Your fullnode is running, and you want to kill the process for a period of time(e.g. for updating deployment)

If your Fullnode is running in GCP image or Docker, please add `sudo` before commands in this tutorial, and DO NOT SHUT DOWN the gcp machine/image!

## Kill the olfullnode process

1. check if your fullnode is running

```
ps aux | grep olfullnode
```

if you see the result similar to below, then proceed to next step:

> For different environment the result structure may be different, what we need is the process number in this step

![](https://i.imgur.com/nfVCXWA.png)

2. kill the fullnode process

Use the process number from last step that has a description of `/some_path/olfullnode node ...`, which is `10870` in this case:

```
kill 10870
```

3. re-check if your fullnode is running

after 1 to 2 seconds, run command below:

```
ps aux | grep olfullnode
```

The previous result that contains `/some_path/olfullnode node ...` should be gone

## Backup Your Credential

**This is recommended if you are a validator**

> This tutorial applies to the below scenario you may find yourself in:

> You want to backup your keys to a secure place, to avoid potential loss

**If you are using docker to run the node, follow [this](https://github.com/Oneledger/protocol/wiki/Backup-your-keys-v0.16.3(Docker-version))

1. go to your node folder, `$OLDATA` should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $OLDATA
```

2. make sure your olfullnode process is killed, as discussed above. 


3. backup all credential files

3.1 if your node is in a local machine

```
cp -r consensus/config PATH_TO_DESTINATION_FOLDER/config
cp -r nodedata/accounts.db PATH_TO_DESTINATION_FOLDER/accounts.db
```

if there is `keystore` folder under `$OLDATA`:

```
cp -r keystore PATH_TO_DESTINATION_FOLDER
```
after this step, see if the files are there:
```
cd PATH_TO_DESTINATION_FOLDER
ls
```
you will see a folder names `olbackup` in current folder, inside this `olbackup`, the file struture will be similar to below:
```
├── accounts.db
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


3.2 if your node is in gcp

```
mkdir ~/olbackup
```

```
sudo cp -r consensus/config ~/olbackup/config
sudo cp -r nodedata/accounts.db ~/olbackup/accounts.db
```

if there is `keystore` folder under `$OLDATA`:

```
sudo cp -r keystore ~/olbackup
```

```
cd ~
```

change the permission of the backup folder

```
sudo chmod -R 777 olbackup
```

compress the backup to a file

```
tar -cvf backup.tar olbackup
```

```
ls
```
you will see a file names `backup.tar` in current folder

after this, remove the folder:
```
rm -rf olbackup
```
and check if the `backup.tar` file can be successfully decompressed:
```
tar -xvf backup.tar
```
after this step, see if the files are there:
```
ls
```
you will see a folder names `olbackup` in current folder
```
cd olbackup
ls
```
you will see similar to below
```
accounts.db  config  keystore
```

finally download the backup file
```
cd ~
```
```
pwd
```
this will show the current path as `CURRENT_PATH` for example

then find the setting button at top right corner, and click "Download File", then input `CURRENT_PATH/backup.tar`

on your computer, double click/uncompress the file to any location, and check if the structure is similar to below:

```
├── accounts.db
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

4. keep your credential files in an offline secure place
