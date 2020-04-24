# JSONRPC Backend

## Services
* `broadcast`
* `tx`
* `query`
* `owner`
* `node`
* `eth`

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
  * Send
    * `tx.CreateRawSend`
      * Creates a transaction that will allow the user to send funds from one address to another.
  * Staking 
    * `tx.ApplyValidator`
      * Creates a transaction allowing the user's node to apply to become a validator. 
      * User needs to provide a staking address and an amount to contribute. 
    * `tx.WithdrawReward`
      * Creates a transaction to withdraw any of the block rewards accumulated by a given validator. 
      * User needs to provide an address for the rewards to be sent to. 
    * `tx.PurgeValidator`
      * Creates a transaction to purge a validator from the network.
      * This transaction can only be sent by an administrator.
  * ONS (Oneledger Name Service)
    * `tx.ONS_CreateRawCreate`
      * Creates a transaction that creates a new domain given a beneficiary address.
    * `tx.ONS_CreateRawUpdate`
      * Creates a transaction to update the domain specified.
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
