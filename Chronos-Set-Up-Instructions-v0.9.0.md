## Summary
This document explains how to download and setup a OneLedger node for the Chronos testnet.

## Download and Installation Instructions
There are two basic ways of setting up a OneLedger node (olfullnode). The preferred method is to set up with a docker container (available for v0.8.0+). An alternative method is set up the code direct from the github source code repo, which is discussed at the end. 

### Docker Setup
1. Install Docker:<br/>
<https://docs.docker.com/install/><br/>
<https://docs.docker.com/install/linux/linux-postinstall/>

2. Download the OneLedger docker container from DocketHub: 
```
$ docker pull oneledger/chronos
```
3. Start the container:
```
$ docker run -it -d --name fullnode oneledger/chronos:latest /bin/bash
```
By starting the container, the fullnode will also start automatically, no additional set up required. To interact with fullnode 
```
$ docker exec -it fullnode /bin/bash
```
4. All of the data and the log files are store under the directory stored in OLDATA environment variable: <br/>
```
$ cd $OLDATA
```
5. In the container, there are scripts to make it easy to stop and start the node if its required to restart the fullnode without a hard reset(erase the block data):
```
$ startNode 
```
```
$ stopNode
```
6. The two primary log files to check the health of the system are olfullnode.log that lists the olfullnode output as the node handled transactions and committed blocks, and consensus.log which lists out the consensus process as the node interacts with the rest of the chain: 
```
$ more olfullnode.log
```
```
$ more consensus.log
```
7. For getting tokens, Account and Identity creation, as well as listing the node data, working with contracts and issues swaps, please see the OneLedger Chronos Tutorial:

### Stopping/Cleaning the Node (Hard Reset)

To do a hard reset, we can just stop the container
```
$ docker stop fullnode 
```
then do a quick clear on the stopped containers and delete its volumes assigned by docker engine by default upon running the container    
```
$ docker system prune --volumes
```
Note/Warning: the command above will delete all the stopped containers. dangling images and volumes not used by at least one container. Therefore, if we want to be more cautious with deleting the stopped container, we need to delete the container and its volume individually, however, this is not necessary in most cases. 
 
Lastly, start a new container 
```
$ docker run -it -d --name fullnode oneledger/chronos:latest /bin/bash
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
