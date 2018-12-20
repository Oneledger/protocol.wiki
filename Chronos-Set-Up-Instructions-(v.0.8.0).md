## Summary
This document explains how to download and setup a OneLedger node for the Chronos testnet.

<br/>

## Download and Installation Instructions
There are two basic ways of setting up a OneLedger node (olfullnode). The preferred method is to set up with a docker container (available for v0.8.0+). An alternative method is set up the code direct from the github source code repo, which is discussed at the end. 

<br/>

### Docker Setup
1. Install Docker:<br/>
<https://docs.docker.com/install/><br/>
<https://docs.docker.com/install/linux/linux-postinstall/>

2. Download the OneLedger docker container from DocketHub 
```
$ docker pull oneledger/chronos
```

3. Make a directory for the node to store it’s files<br/>
```
$ cd ~
```
```
$ mkdir testnet
```
Note: For some setups, the docker container doesn’t have permission to access the mounted volume, as a temporary workaround for this issue, we can open up the permissions on testnet to allow any process on the machine access. In the future we’ll find a more secure means of accomplishing this:
```
$ chmod 777 testnet
```
```
$ cd testnet
```

4. Start the container using a local testnet directory (can be ~/testnet), specify an open port (26611, but it can be changed) and attach to its console:
```
$ docker run -it -d --name oneledgernode --volume $(pwd):/home/oneledger/.olfullnode -p 26611:26611 oneledger/chronos
```
```
$ docker attach oneledgernode
```
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**CTRL-P + CTRL-Q quits the attached container without killing it)**

5. In the container, there is a script to make it easy to copy in the config files and initialize the node:
```
$ bootstrapNode
```

6. In the container, there is also a script to start both the olvm and fullnode<br/>
```
$ startNode
```
7. All of the data and the log files are store under the container’s home directory in the .olfullnode config directory<br/>
```
$ cd ~/.olfullnode
```
```
$ ls
```
8. The two primary log files to check the health of the system are olfullnode.log that lists the olfullnode output as the node handled transactions and committed blocks, and consensus.log which lists out the consensus process as the node interacts with the rest of the chain, 
```
$ more olfullnode.log
```
```
$ more consensus.log
```
9. For getting tokens, Account and Identity creation, as well as listing the node data, working with contracts and issues swaps, please see the OneLedger Chronos Tutorial.

<br/>

### Stopping/Cleaning the Node

You can stop the node at any time with the scripts stopNode, and clean your volume with cleanNode (if we have to do a reset)
```
$ stopNode
```
```
$ cleanNode
```
### Hardening the Node
The Chronos testnet will be visible to the public. All nodes should take precautions to insure that their nodes are not compromised. As well, DDOS protection is highly recommended. 

1. Passwords should have 2FA set
2. Allow for P2P connections
3. Other suggestions: https://www.computerworld.com/article
4. And https://www.rootusers.com/23-hardening-tips-to-secure-your-linux-server/

### Requesting Test OLT Tokens 
OLT test tokens are required to pay fees and to send tokens to other users. For the initial phase of the testnet, we’ll send out the tokens by request.

1. Send email to chronos@oneledger.io
2. Specific Token Request as the title
3. Please include contact information, amount and a valid node account key

### Validator Initialization
1. Setup and configure the node
2. Connect to Chronos testnet
3. Send us your node id and account information to chronos@oneledger.io
4. When we receive the email, we’ll send OLT and a VT token to your node and then send an apply transaction to the chain that will add the node to the validator set.
<br/><br/>

## Other Configuration Issues
### Source Code Setup
The Docker install is considerably easier, but adventurous users may wish to install the OneLedger nodes directly from the repo. Full instructions are available on our github wiki: <https://github.com/Oneledger/protocol>

### Reporting Bugs
There will likely be a few issues that come up as we work through getting the testnet to stabilize. It really helps if everyone will submit bugs. This can be done via Issues on github, but our preferred method would be to send an email to <chronos@oneledger.io> with the following information:

* Screen shots
* Log files for the nodes
* Node id, identities and account information

### Upgrading a Node
We’ll try to make upgrades an infrequent as possible, and provide some limited measure of backward compatibility, but given that there will be some unexpected issues with the underlying algorithms, we assume that all validators will be to be upgraded multiple times.

From DockerHub:

* Download the new image from DockerHub
* Stop the container
* Start the container

From the repo (via GitHub):

* Pull the new release tag
* Stop the node
* Start the node

### Setting up a Whitelist
We are hoping that Chronos will be resilient from DDOS attacks, but as we are running for quite a while, it may become necessary to limit the access to the whole testnet by applying a whitelist of existing nodes. If this situation occurs, we’ll let all of the administrators know in the telegram group, and we’ll supply the lists of accepted IPs. Each node operator will have to apply their own whitelist at their chosen cloud vendor.

### Contact Information
Please feel free to contact us with any suggestions, comments, bugs, issues or questions. For Chronos specific issues please use to following mediums:

Chronos Email: <chronos@oneledger.io><br/>
Telegram (Chronos): <https://t.me/joinchat/Iu1vKxPXLqUdhUqtuDTD5w>
<br/><br/>
For any other community issues, please see our general OneLedger sites:

Website: <https://oneledger.io><br/>
Telegram (official): <https://oneledger.io><br/>
Telegram (announcement): <https://t.me/oneledger_official><br/>
Twitter: <https://twitter.com/OneLedgerTech><br/>
Github: <https://github.com/Oneledger/><br/>
Medium: <https://medium.com/@OneLedger><br/>
LinkedIn: <https://www.linkedin.com/company/oneledger-innovative-tech-inc/><br/>
Youtube: <https://www.youtube.com/channel/UCqazyMCaD7lH-IBZrb33WPg><br/>
Reddit: <https://www.reddit.com/r/Oneledger><br/>
Facebook: <https://www.facebook.com/OneLedgerTech/><br/>



