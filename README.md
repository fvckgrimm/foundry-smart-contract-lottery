## Foundry Smart Contract Lottery

A solidity smart contract for a lottery, using Chainlink (Verifiable Random Function) to choose a random winner form a pool of entries.

## Requirements 

[foundry](https://getfoundry.sh/)


## To-Do:

- [ ] More Test
  - [ ] integration

Fuck an error:

```bash
error: modifier-style base constructor call without arguments
  --> /foundry-smart-contract-lottery/lib/chainlink-brownie-contracts/contracts/src/v0.8/vrf/mocks/VRFCoordinatorV2_5Mock.sol:55:76
   |
55 |     constructor(uint96 _baseFee, uint96 _gasPrice, int256 _weiPerUnitLink) SubscriptionAPI() {
   |                                                                            ^^^^^^^^^^^^^^^^^
   |
```
