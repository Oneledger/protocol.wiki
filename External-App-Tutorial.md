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
//todo which branch
### Install the required dependencies
```
cd ./protocol
git checkout develop
make update
make install
```
If no error occurs, you are good to go.

It takes 8 major steps to create an external app:
- Create your external app folder
- Create error codes package
- Create data package
- Create action(transaction) package
- Create block function package
- Create RPC package
- Register the app into OneLedger Blockchain
- Create integration test using python or any script you like 

# 1. Create your external app folder
Inside `protocol` folder, there is a folder named `external_apps`, everything need to be done will be in this folder only.

The structure inside `external_apps` is shown in the below, which includes a common utility folder, an example project folder and an initialization file.
```
.
├── bid(example project folder)  
├── common(common utility folder)
└── init.go
```
The first step for external app is to create your own external app folder, and give a name to it.
```
.
├── bid(example project folder)  
├── common(common utility folder)
├── new_project
└── init.go
```

# 2. Create error codes package
Create error package and error codes file to define all the error codes used in your external app, you will be provided a range of error codes that pre-allocated to this external app to avoid conflict.

After this is done, your file structure should be similar as below
```
.
├── bid(example project folder)  
├── common(common utility folder)
├── new_project
│   └── new_project_error
│       └── codes.go
└── init.go
```
And you will have similar structure in codes.go(from bid example project)
```
const (
	BidErrInvalidBidConvId = 900001
	BidErrInvalidAsset = 900002
)
```

# 3. Create data package
## Create data folder as below
```
.
├── bid(example project folder)  
├── common(common utility folder)
├── new_project
│   ├── new_project_data
│   └── new_project_error
│       └── codes.go
└── init.go
```
## Create data types that will be used in the external app
Create a new file in your data package.
```
.
├── bid(example project folder)  
├── common(common utility folder)
├── new_project
│   ├── new_project_data
│   │   └── types.go
│   └── new_project_error
│       └── codes.go
└── init.go
```
And define your data types here (from bid example project)
```
type (
	BidConvId            string
	BidConvState         int
	BidAssetType         int
	BidConvStatus        bool
	BidOfferStatus       int
	BidOfferType         int
	BidOfferAmountStatus int
	BidDecision          bool
)
```

## Define classes that will be used in the external app
This is the classes/objects that you want to utilize to represent single entry of data object in the external app.

For example, this is a note if your app is a notebook, a product if your app is a product management system.
```
.
├── bid(example project folder)  
├── common(common utility folder)
├── new_project
│   ├── new_project_data
│   │   ├── types.go
│   │   └── your_data_object.go
│   └── new_project_error
│       └── codes.go
└── init.go
```
And the result in `your_data_type.go` should at least include a type definition and a constructor as below (from bid example project)

⚠️ Use proper json tag so that it can be successfully serialized and deserialized.
```
type BidConv struct {
	BidConvId   BidConvId    `json:"bidId"`
	AssetOwner  keys.Address `json:"assetOwner"`
	Asset       BidAsset     `json:"asset"`
	AssetType   BidAssetType `json:"assetType"`
	Bidder      keys.Address `json:"bidder"`
	DeadlineUTC int64        `json:"deadlineUtc"`
}

func NewBidConv(owner keys.Address, asset BidAsset, assetType BidAssetType, bidder keys.Address, deadline int64, height int64) *BidConv {
	return &BidConv{
		BidConvId:   generateBidConvID(owner.String()+asset.ToString()+bidder.String(), height),
		AssetOwner:  owner,
		Asset:       asset,
		AssetType:   assetType,
		Bidder:      bidder,
		DeadlineUTC: deadline,
	}
}
```
🛠If your data object is an entity that designed to be traded/exchanged among users, you can use `keys.address` as data type for that field. This represents an address on the blockchain network.

# 4. Create action(transaction) package
# 5. Create block function package
# 6. Create RPC package
# 7. Register the app into OneLedger Blockchain
# 8. Create integration test using python or any script you like
