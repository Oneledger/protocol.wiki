This tutorial will focus on how to create an app on top of OneLedger blockchain protocol. This app will be referred as "external app" in this tutorial.
# Introduction
Blockchain is a Distributed Ledger Technology (DLT), that abstracts away trust among 2 or more parties by introducing a technology that is unhackable, immutable and trusted. Any use case that involves trust between 2 or more parties, is where blockchain can be applied, and so it’s thought of regularly in Supply Chain and Logistics, Finance, Insurance, Litigation, Health Care and many others. 

Unlike Bitcoin with Proof of Work (PoW), OneLedger blockchain network is based on Proof of Stake (PoS), which will increase transactions per second (TPS) and create sidechains for higher throughput.

An external app will contains 4 layers in total to utilize the OneLedger blockchain network. 
- Data Layer: store varies data that will be used in the app
- Transaction Layer: any actions in the blockchain system will be executed as a transaction, and this transaction will be processed multiple times in the blockchain network to let all the blockchain node reach a consensus state.
- RPC Layer: in order to interact with blockchain network, for example, trigger the transactions in transaction layer, or query data from data layer, we need RPC layer to be able to make RPC request to block chain network.
- Block Function Layer: block function provides the ability to run transactions without manually triggering it by RPC request, it will allow automatic or routine based transaction to be executed.

# 0. Pre-Start
## System Requirements

Ensure your system meets the following requirements:

Operating System must be one of the following:
- macOS
  - Ensure Xcode Developer Tools is installed(only command line version is needed)
- A Debian-based Linux distribution
  - Ubuntu is recommended for the smoothest install, otherwise you will have to set up your distribution for installing PPAs
- [Go](https://golang.org/) version 1.11 or higher
- [git](https://git-scm.com/)

## Configurations
### Setup Environment Variables
Use `which go` to check were Golang is installed

In your `.bashrc` or `.zshrc` file, set up environment variables as below:
```
export GOPATH="folder for all your Golang project"
export PATH=$PATH:$GOPATH/bin
export GO111MODULE=auto
export GOROOT="folder where Golang is installed"
export OLROOT="$GOPATH/src/github.com/Oneledger"
export OLTEST="$OLROOT/protocol/node/scripts"
export OLSCRIPT="$OLROOT/protocol/node/scripts"
export OLSETUP="$OLROOT/protocol/node/setup"
export OLDATA="$GOPATH/test"
```
and source it(choose `.bashrc` or `.zshrc` that you are using)
```
source ~/.bashrc
```
### Clone the repo
```
cd $OLROOT
git clone github.com/Oneledger/protocol
```
### Install the required dependencies
```
cd ./protocol
make update
make install
```
If no error occurs, you are good to go.

todo figure out how many parts later

It takes 8 major steps to create an external app:
- Create your external app
- Create error codes package
- Create data package
- Create action(transaction) package
- Create block function package
- Create RPC package
- Register the app into OneLedger Blockchain
- Create integration test using python or any script you like 

# 1. Create your external app


# 2. Create error codes package

# 3. Create data package
# 4. Create action(transaction) package
# 5. Create block function package
# 6. Create RPC package
# 7. Register the app into OneLedger Blockchain
# 8. Create integration test using python or any script you like
