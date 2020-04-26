# JSONRPC Backend

  * [Services](#services)
    + [Broadcast [`broadcast`]](#broadcast---broadcast--)
    + [Transaction [`tx`]](#transaction---tx--)
    + [Query [`query`]](#query---query--)
    + [Owner [`owner`]](#owner---owner--)
    + [Node [`node`]](#node---node--)
    + [Ethereum [`eth`]](#ethereum---eth--)


## Services
* `broadcast`
* `tx`
* `query`
* `owner`
* `node`
* `eth`

<pre><code>
//Request 
{
    "method": [Service Method],
    "params": [Parameter List ...],
    "id": [Caller ID],
    "jsonrpc": "2.0"
}
    
//Response
{
    "jsonrpc":"2.0", 
    "id": [Caller ID], 
    "result": [Method Response]
}
</code></pre>

### Broadcast [`broadcast`]
* Used for broadcasting transactions to other nodes in the network 

* Each method requires: 
  * `rawTx` 
  * `signature` 
  * `publicKey`

* We authorize the broadcast to be sent in the following way:
  1. De-serialize the `rawTx` into `action.BaseTx` structure
  2. Validate whether the signer's address matches the public key
  3. Verify the `signature` of `rawTx` using the `publicKey`
  4. Iff ii. & iii. are true, then add Signer properties to `action.baseTx` and proceed to broadcast. If any of the above fails, abort broadcasting procedure.

**Methods:**
  * `broadcast.TxAsync`
    * Fastest method, returns almost instantly with the `hash`
    * Does not guarantee the transaction has entered the `Mempool`
  * `broadcast.TxSync`
    * Returns when the transaction enters the `Mempool`
  * `broadcast.TxCommit`
    * Waits until the transaction to be committed is committed to the block. Does not guarantee a return if the transaction fails

### Transaction [`tx`]
  * **Public** service for building and retrieving raw transactions which a user can sign locally on their end.
  * Each method returns a `rawTx` that can be signed by the user.

**Methods:**  
Send:  
* `tx.CreateRawSend`
  * Creates a transaction that will allow the user to send funds from one address to another.
<pre><code>
//Parameter List
{     
    "from":[From Address]
    "to":[To Address]
    "amount":[Amount]
    "gasPrice":[Gas Price]
    "gas":[Gas Limit]
}
//Response
{
    "rawTx":[Raw Send Transaction (Base64 encoded)]
}
//Example
</code></pre>

Staking:  
* `tx.ApplyValidator`
  * Creates a transaction allowing the user's node to apply to become a validator. 
  * User needs to provide a staking address and an amount to contribute. 
* `tx.WithdrawReward`
  * Creates a transaction to withdraw any of the block rewards accumulated by a given validator. 
  * User needs to provide an address for the rewards to be sent to. 
* `tx.PurgeValidator`
  * Creates a transaction to purge a validator from the network.
  * This transaction can only be sent by an administrator.
<code><pre> 
</code></pre>  

ONS (Oneledger Name Service):  
* `tx.ONS_CreateRawCreate`
  * Creates a transaction that creates a new domain given a beneficiary address.
<pre><code>//Parameter List
{
    "owner":[Owner address of Domain]
    "account":[Beneficiary Account]
    "name":[Domain Name]
    "uri":[Optional link for domain]
    "buyingPrice":[Amount contributed to buying domain]
    "gasPrice":[Gas Price]
    "gas":[Gas Limit]
}
//Response
{
    "rawTx":[Raw Transaction base64 encoded]
}
//Example
{
    "jsonrpc":"2.0",
    "params":{
        "account":"0lt7065363c3a4cb58ddfb7f5d12d501a8b6758ed44",
        "name":"alice.ol",
        "buyingPrice":{
            "currency":"OLT",
            "value":"1002345000000000000000"
        },
        "gas":40000,
        "owner":"0lt7065363c3a4cb58ddfb7f5d12d501a8b6758ed44",
        "gasPrice":{
            "currency":"OLT",
            "value":"1000000000"
        }
    },
    "method":"tx.ONS_CreateRawCreate",
    "id":123
}
{
    "jsonrpc":"2.0",
    "id":123,
    "result":{
        "rawTx":"eyJ0eXBlIjozMywiZGF0YSI6ImV5SnZkMjVsY2lJNklqQnNkRGN3TmpVek5qTmpNMkUwWTJJMU9HUmtabUkzWmpWa01USmtOVEF4WVRoaU5qYzFPR1ZrTkRRaUxDSmhZMk52ZFc1MElqb2lNR3gwTnpBMk5UTTJNMk16WVRSallqVTRaR1JtWWpkbU5XUXhNbVExTURGaE9HSTJOelU0WldRME5DSXNJbTVoYldVaU9pSmhiR2xqWlM1dmJDSXNJblZ5YVNJNklpSXNJbUoxZVdsdVoxQnlhV05sSWpwN0ltTjFjbkpsYm1ONUlqb2lUMHhVSWl3aWRtRnNkV1VpT2lJeE1EQXlNelExTURBd01EQXdNREF3TURBd01EQXdJbjE5IiwiZmVlIjp7InByaWNlIjp7ImN1cnJlbmN5IjoiT0xUIiwidmFsdWUiOiIxMDAwMDAwMDAwIn0sImdhcyI6NDAwMDB9LCJtZW1vIjoiOGRlODIwNGEtODgwYy0xMWVhLTljYTEtZGNmYjQ4MTQ1NjkwIn0="
    }
}
</code></pre> 
* `tx.ONS_CreateRawUpdate`
  * Creates a transaction to update the domain specified.
<code><pre> 
</code></pre> 
* `tx.ONS_CreateRawRenew`
  * Creates a transaction to renew a domain by a certain number of blocks. 
  * The number of blocks are determined by the amount of OLT contributed in the request.
* `tx.ONS_CreateRawSale`
  * Creates a transaction that changes the status of a domain to be "on sale". 
  * Once the domain is put "on sale", other users will be allowed to purchase the domain.
* `tx.ONS_CreateRawBuy`
  * Creates a transaction that attempts to purchase the domain given in the request.
* `tx.ONS_CreateRawSend`
  * Creates a transaction that can send funds from an address to a particular domain.
* `tx.ONS_CreateRawDeleteSub`
  * Creates a transaction to delete a subdomain. 

### Query [`query`]
  * **Public** service to query details from the oneledger network .

**Methods:**
  * Balance
    * `query.Balance`
      * Return the balance of the address provided
  * ListValidators 
    * `query.CreateRawExtRedeem`
      * Returns a list of all validators in the network
  * List Currencies 
    * `query.ListCurrencies`
      * Returns a list of all the currencies supported by the network.
  * Currency Balance 
    * `query.ListCurrencies`
      * Takes an address an a currency as input.
      * Returns the currency balance for that address
  * Fee Options 
    * `query.FeeOptions`
      * Returns the fee options ,which includes the currency and decimal points used to pay oneledger fees.
  * List Currencies 
    * `query.ListCurrencies`
      * Returns a list of all the currencies supported by the network.
  * Tx 
    * `query.Tx`
      * Takes a oneledger transaction as input.
      * Return the details for the transaction 

### Owner [`owner`]
  * **Private** service to maintain accounts on the current node.
  * Provides service to sign transactions using specific accounts. 

**Methods:**
  * `owner.AddAccount`
    * Adds an account to the node wallet.
  * `owner.GenerateNewAccount`
    * Generates new account on the node wallet given a name. 
    * An address will be generated internally.
  * `owner.DeleteAccount`
    * Deletes an account from the node wallet.
  * `owner.ListAccounts`
    * Lists all accounts currently on the node wallet.
  * `owner.ListAccountAddresses`
    * Lists the addresses of each account currently on the node wallet.
  * `owner.SignWithAddress`
    * Signs a raw transaction provided in the request and returns the signature and public key of the account used to sign.
  * `owner.NewAccount`
    * Creates new account by generating a new key pair and setting the name provided in the request. 

### Node [`node`]
  * **Public** service for querying public information about the current node

**Methods:**
  * `node.NodeName`
    * Returns the name of the current node. 
  * `node.Address`
    * Returns the address of the current node.
  * `node.ID`
    * Returns the ID of the current node.
    * This will be retrieved internally using the tendermint node key. 

### Ethereum [`eth`]
  * **Public** service for inter-op transactions (Lock and Redeem ) with the ethereum network .

**Methods:**
  * Lock
    * `eth.CreateRawExtLock`
      * Takes users ethereum adress as input.
      * Creates an unsigned ethereum transaction for the user.
    * `eth.CreateRawExtLock`
      * Takes a signed ethereum transaction as input 
      * Create and returns a raw oneledger transaction for Lock.
  * Redeem 
    * `eth.CreateRawExtRedeem`
      * Takes a signed ethereum redeem transaction as input .
      * Create and returns a raw oneledger transaction for redeem.
  * Tracker Status 
    * `eth.GetTrackerStatus`
      * Returns the status of the tracker provided.
    * `eth.GetFailedTrackerStatus`
      * Returns the status of the tracker if it failed ,else returns an error
    * `eth.GetFailedTrackerStatus`
      * Returns the status of the tracker if it successfully completed  ,else returns an error
