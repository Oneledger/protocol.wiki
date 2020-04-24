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
