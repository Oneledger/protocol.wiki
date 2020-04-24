# JSONRPC Backend

## Services
* broadcast
* tx
* query
* owner
* node
* eth

### Broadcast [broadcast]
* Used for broadcasting transactions to other nodes in the network 
* Each method requires: 
  * rawTx 
  * signature 
  * publicKey
* We authorize the broadcast to be sent in the following way:
  1. Deserialize the rawTx into action.BaseTx structure
  2. Validate whether the signer's address matches the public key
  3. Verify the signature of rawTx using the publicKey
  4. Iff 2. & 3. are true, then add Signer properties to action.baseTx and proceed to broadcast. If any of the above fails, abort broadcasting procedure.
