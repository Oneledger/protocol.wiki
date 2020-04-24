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
      *