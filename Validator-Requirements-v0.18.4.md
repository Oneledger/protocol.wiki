## Summary
This document outlines the requirements and expectations for the hosting of OneLedger validator full nodes that can access the OneLedger v0.18.4 Frankenstein release.

This document includes instructions for the base setup, integrating the testnet back to larger enterprise environments, and a full explanation for the staking and fees as they relate to this environment.

## Frankenstein Expectations
For stability, most validator nodes will require 24/7 uptime to ensure that the testnet can reach consensus reliably. 

Validators will:

* Monitor the full node status and produce alerts if the node is down.
* React to the alerts and restart the full node.
* Pause the full node if requested by OneLedger.
* Collect the logs and submit a crash report to OneLedger.
* Upgrade the full node at times when scheduled.
* Reset the testnet blockchain if required.

Instructions for all of these operations are provided in the OneLedger Setup Instructions document and the OneLedger Frankenstein tutorial document.

## Validator Node Hosting Requirements
The OneLedger protocol will be hosted on the cloud since it requires access via P2P to a large number of dynamically changing nodes. 

* Supported Operating Systems: Linux, MacOS
* Cloud hosted VM, 4GB RAM, 1 TB disk, Full Internet access
* Preferred hosting: Google Cloud, AWS, Digital Ocean
* Full node is setup as a Docker build on a VM
* Must config ports in VM for P2P
* Must harden the server
* May have to configure whitelist (if there are DDOS problems)

## Frankenstein Tokens and Fees
**NOTE:** Staking has been turned off for the validators for Frankenstein. For the initial setup, the validators have been vetted, and since the token is only for testing, slashing has no effect. To become a validator, a full node needs to be explicitly issued a validator token. Later versions of Frankenstein will have staking fully turned on.

OneLedger will issue test OLT tokens to the validator on request. 

These issued tokens will be available online and will be large enough to cover:

* Staking costs
* Fees for unlimited transactions
* Slashing for PoS is disabled

## Support

The testnet installation is designed for simple installation and low maintenance. However there are occurrences where hosts will require assistance or advice:

* OneLedger will provide documentation and installation assistance.
* OneLedger will reply to emails and Telegram inquiries within a reasonable timeframe.
* OneLedger will provide access to the software via the Internet.
* Enterprise Installation (available in v1.2.0).

Many internal Enterprise setups require that a lightweight component is installed in the demilitarized zone (DMZ) to provide consistent access to systems using the SDK in production. This is an optional setup to support central systems access to the gateway.

* May need a VPN from the Cloud to DMZ (fixed IPs)
* May need to install SDK to access DMZ router (fixed IPs)