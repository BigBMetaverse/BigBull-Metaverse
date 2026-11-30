# BigBull Metaverse (BIGM)

Official project website: https://www.bigbullmetaverse.com

This repository organizes the BIGM token metadata supplied for four EVM-compatible
networks: Polygon, BNB Smart Chain, Sonic, and Avalanche C-Chain.

## Network deployments

| Network | Chain ID | Contract address | Decimals |
|---|---:|---|---:|
| Polygon | 137 | `0xF9B995a92031DE24EC70a1448F65aAAA9e6e65E7` | 18 |
| BNB Smart Chain | 56 | `0xF9B995a92031DE24EC70a1448F65aAAA9e6e65E7` | 18 |
| Sonic | 146 | `0xF9B995a92031DE24EC70a1448F65aAAA9e6e65E7` | 18 |
| Avalanche C-Chain | 43114 | `0xF9B995a92031DE24EC70a1448F65aAAA9e6e65E7` | 18 |

## Verification note

The project supplied the same contract address and 18 decimals for all four networks.
An identical address can exist on multiple EVM networks, but this does not by itself
prove that the contract is deployed on each network. Before submitting this repository
to a listing platform, verify each network's explorer page and confirm the deployed
contract is the official BIGM token and reports 18 decimals.

## Files

- `tokens/polygon.json`
- `tokens/bnb-chain.json`
- `tokens/sonic.json`
- `tokens/avalanche.json`
- `docs/token-details.md`

This repository is a metadata package. Creating it does not automatically list
BIGM on wallets, data aggregators, decentralized exchanges, or centralized exchanges.
Each platform has its own application and review process.
