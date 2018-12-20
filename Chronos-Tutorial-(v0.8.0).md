## Summary
This document includes a tutorial on how to interact with the OneLedger Chronos testnet.
<br/><br/>

## Main Instructions
OneLedger is a full blockchain that supports cross-chain functionality and smart contracts. For instructions on how to set up, start and stop a node please see our OneLedger Chronos Setup Instructions.

### Create an Account
To see all of the accounts on a given node, and all of the global identities that have been properly registered with the chain. 
```
$ olclient update --account "LocalAccountName"
```

### List Accounts
To see all of the accounts on a given node, and all of the global identities that have been properly registered with the chain. 
```
$ olclient list
```

### Request Tokens
Send an email request to <chronos@oneledger.io> to ask for tokens. An automated faucet will be added later

### Register an Identity
To see all of the accounts on a given node, and all of the global identities that have been properly registered with the chain. 
```
$ olclient register --identity "GlobalIdentity" --account "LocalAccountName" --node "MyNodeName"
```

### Send Tokens
An account or an identity can send tokens to another account or identity on the chain. 
```
$ olclient send --party {id|account} --counterparty {id|account} --amount {amount} --fee {fee} --currency
```

### Check the Logs
For health checks it may be necessary to check the log files. There are 3 basics for files for any given node:
* General olfullnode logging information
* Tendermint consensus logging
* OLVM smart contract execution logging
```
$ cd $OLROOT
$ more olfullnode.log
$ more consensus.log
$ more olvm.log
```

### Install a Script
Smart contracts can be installed globally on the chain. Once installed, they can be executed by any account. 
```
$ olclient install --owner “OwnerName” --name “ScriptName” --version “v0.0.1” --fee 0.1
```

### Execute a Script
To execute a smart contract on the blockchain.
```
$ olclient execute --owner “OwnerName” --name “Test” --version “v0.0.1” --fee “0.1”
```

### Perform a Swap
Issue a swap between two parties and two chains. For this to work, both parties need to have both respective chain nodes setup. Both parties have to issue the same swap, with the same parameters so that the chain will match them and start the processing.
```
$ olclient swap --party “PartyName” --counterparty “CounterPartyName” --nonce 28 --amount 10.0 --currency “BTC” --exchange 30.2 --excurrency “ETH” --fee “0.1”
```

### Contact Information
Please feel free to contact us with any suggestions, comments, bugs, issues or questions. For Chronos specific issues please use to following mediums:

Chronos Email: chronos@oneledger.io<br/>
Telegram (Chronos): https://t.me/joinchat/Iu1vKxPXLqUdhUqtuDTD5w

For any other community issues, please see our general OneLedger mediums:

Website: https://oneledger.io<br/>
Telegram (official): https://oneledger.io<br/>
Telegram (announcement): https://t.me/oneledger_official<br/>
Twitter: https://twitter.com/OneLedgerTech<br/>
Github: https://github.com/Oneledger/<br/>
Medium: https://medium.com/@OneLedger<br/>
Linkedin: https://www.linkedin.com/company/oneledger-innovative-tech-inc/<br/>
Youtube: https://www.youtube.com/channel/UCqazyMCaD7lH-IBZrb33WPg<br/>
Reddit: https://www.reddit.com/r/Oneledger<br/>
Facebook: https://www.facebook.com/OneLedgerTech/


