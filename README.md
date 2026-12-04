# SIC Serious Four (SSER4)

SSER4 is a testnet token launched on the Kenomic token-launch platform (Ethereum Sepolia) as a
serious, fully specified token-economics experiment. It was designed with complete allocations,
vesting, staking and incentives parameters, launched through Kenomic's bonding curve, and
graduated to AMM-live status.

> Testnet only. SSER4 has no monetary value and is not offered for sale. This page documents the
> design and on-chain record of the experiment.

## Contracts (Ethereum Sepolia)

| Item | Address |
|---|---|
| Token (SSER4) | `0x44E9926ABEd5D94f4139df19249057D2ccD71FAF` |
| Kenomic factory | `0x6F9CA5693ca4caBa580b8039d5F65569Fc35d450` |
| Bonding curve | `0x11935f80d8986cC9DEeEb97fa0D4C398A2504c81` |
| Base asset (K2USD) | `0x4EeF93356089c7997528b764cbd937416c259D61` |
| Creator | `0x13F322d54710171E7B7F348F5b74A8954740C9ab` |

Launch state: graduated (launchState 3, AMM live) after the bonding curve reached its
virtual-reserve graduation threshold.

## Tokenomics

- Max supply: 1,000,000,000 SSER4
- Allocations (basis points of supply):
  - Owner — 10.00% (12-month vesting)
  - Community rewards — 79.80% (48-month vesting; funds the incentives program)
  - Liquidity — 10.00%
- Creator fee: 1.00% (100 bps) to the creator address
- Incentives: enabled, paid from the Community rewards allocation over 48 months
- Staking: enabled, max stake duration 365 days, 7-day unbonding
- Bonding curve: virtual reserve 1,000,000,000 base units (graduation threshold),
  initial price 1000 x 10^12

## Why this design

The experiment tests whether a community-weighted allocation (79.8% to community rewards with
long vesting) plus staking can sustain a fair launch through graduation without insider-heavy
supply. The full launch parameters are reproducible from the factory's `LaunchCompleted` event
and the bonding-curve state on Sepolia.

## Verify on-chain

- Factory `getLaunchState(0x44E9926ABEd5D94f4139df19249057D2ccD71FAF)` returns 3 (AMM live).
- Bonding curve `isGraduated(0x44E9926ABEd5D94f4139df19249057D2ccD71FAF)` returns true.
