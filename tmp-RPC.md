# JSONRPC Backend

## Services
* `broadcast`
* `tx`
* `query`
* `owner`
* `node`
* `eth`


### Ethereum [`eth`]
  * **Public** service for inter-op trasactions (Lock and Redeem ) with the ethereum network .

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
  
