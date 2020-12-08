> This tutorial applies to the below scenario you may find yourself in:

> Your fullnode is running, and you want to shut down it for a period of time(e.g. for updating deployment)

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

**This is highly recommended whenever you shutdown the fullnode**
1. go to your node folder, `$OLDATA` should already exist as your environment variable, see [Kratos-Fullnode-Set-Up-Instructions-v0.16.3](https://github.com/Oneledger/protocol/wiki/Kratos-Fullnode-Set-Up-Instructions-v0.16.3)

```
cd $OLDATA
```

2. backup all credential files

2.1 if your node is in a local machine

```
cp -r consensus/config PATH_TO_DESTINATION_FOLDER
```

if there is `keystore` folder under `$OLDATA`:

```
cp -r keystore PATH_TO_DESTINATION_FOLDER
```

2.2 if your node is in gcp

```
mkdir ~/olbackup
```

```
sudo cp -r consensus/config ~/olbackup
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
you will see a folder names `olbackup` in current folder, inside this `olbackup`, the file struture will be similar to below:
```
├── config
│   ├── addrbook.json
│   ├── genesis.json
│   ├── node_key.json
│   ├── priv_validator_key.json
│   └── priv_validator_key_ecdsa.json
└── keystore
    └── OL_2020-09-11T17:39:36.888996000EDT_0lt2dfd011ba5e3c8186c76bec7dc09ca04d3d2bd59
```

finally download the backup file
```
cd ~
```
```
pwd
```
this will show the current path as `current_path` for example

then find the setting button at top right corner, and click "Download File", then input `current_path/backup.tar`


3. keep your credential files in an offline secure place
