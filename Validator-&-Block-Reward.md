## Who earns block reward
Block reward is distributed to active validators who voted blocks.

## How to check validator active status and power
Run command ```olclient validatorset``` to see validator status.

```
Active true
Address 0lt2d568d7e68a37ed47fdae0f612b1538d796c9785
StakeAddress 0lt889514a83f5013c8ed7c279202fb04324c40883b
Power 3000000
Name 0
Staking 3000000
```

## How much block reward a validator can earn in one block
Assume that [validator-1, validator-2, validator-3] voted block H and the amount of block reward for block H is 9 OLT.
Each validator will able to earn its share of 9 OLT proportionally based on its power in height H+1.

## Check reward information for a specific validator
Run below command to see reward information, .
```olclient call query.GetTotalRewardsForValidator {\"validator\":\"0lt2d568d7e68a37ed47fdae0f612b1538d796c9785\"}```

```
{
  "address": "0lt2d568d7e68a37ed47fdae0f612b1538d796c9785",
  "matureBalance": "675646403141504552440",
  "pendingAmount": "1824490612636249422",
  "totalAmount": "677470893754140801862",
  "withdrawnAmount": "0"
}
```




