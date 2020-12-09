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

please see the link:

https://github.com/Oneledger/protocol/wiki/Backup-your-keys-v0.16.3
