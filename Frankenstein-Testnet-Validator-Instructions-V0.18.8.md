## Summary
This document explains how to become a validator for the Frankenstein testnet.

NOTE that being a validator, means having to ensure the node is running 24/7 as well as responding to any testnet issues in a timely manner. Anyone can apply for this role by sending email to chronos@oneledger.io, but we reserve the right to only let nodes with reasonable operational environments become validators.

Validators will earn a portion of the test OLT tokens as fees are processed by Frankenstein. 

## Installation

Validators should follow the fullnode installation instructions located at: 
[Set Up Instructions](https://github.com/Oneledger/protocol/wiki/Frankenstein-Fullnode-Set-Up-Instructions-v0.18.4)

## Application

Validators should send email to chronos@oneledger.io with:
* Node and account information
* Information about who they are, why they want to be a validator and what their current operations environment is. 

If their application is accepted, they will receive a VT token through the Frankenstein chain.

## Identity

Validators need to have an identity on the chain:

```
$ olclient register --identity {NewIdentity} --account {ExistingLocalAccount} --fee 0.1
```

## Activation

Issue an apply validator command. The node will become a validator in the next round. 
```
$ olclient applyvalidator --id {Identity} --amount {1}
```

## Deactivation

If for any reason, the fullnode is expected to be down for a long period of time, we request that validators remove themselves out of the validator set before shutting down.

Issue an apply validator command with the purge flag set to true. The node will be removed as a validator in the next round. 
```
$ olclient applyvalidator --id {Identity} --purge true
```

