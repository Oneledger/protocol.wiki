Before go through the tutorial, make sure you have olfullnode and olclient binary available, otherwise refer to [HERE](https://github.com/Oneledger/protocol/wiki/Frankenstein-Fullnode-Set-Up-Instructions-v0.18.4) to setup the environment.

- [Account management](#account-management)
  * [Create an account](#create-an-account)
  * [List your account on the node](#list-your-account-on-the-node)
  * [Delete an account](#delete-an-account)
  * [Get account private key(this command with reveal your private key)](#get-account-private-key-this-command-with-reveal-your-private-key-)
- [Transfer and Balance](#transfer-and-balance)
  * [Send](#send)
  * [Check Balance](#check-balance)


## Account management

### Create an account
```
cd $OLDATA
olclient account add --name "your preferred name for memorisation"  

```
then input the password to protect the account.

or 
```
olclient account add --name "your preferred name for memorisation" --password "your password"
```


### List your account on the node
```
olclient list 
```


### Delete an account 
```
olclient account delete --address "account address that you want to delete"
```
then input the password for verification



### Get account private key(this command with reveal your private key)
```
olclient account get --address "account address that you want to get private/public key"
```
then input the password for verification


## Transfer and Balance 

### Send 
```
olclient send --party "your address" --counterparty "address you want to send token to" --amount "100" --fee 0.00000001 --currency OLT 

```
then input the password for verification


### Check Balance 
```
olclient balance --address "the address you want to check"
```

### Get token from faucet (only for frankenstein testnet)
```
curl -X POST -H "Accept: application/json" -H "Content-Type: application/json" https://fullnode-faucet.oneledger.network/jsonrpc -d '{"id": "test", "jsonrpc": "2.0", "method": "faucet.RequestOLT", "params": {"address":"deadbeefdeadbeefdeadbeefdeadbeefdeadbeef", "amount":50}}'
```

