# USDT.z

BEP-20 token on BNB Smart Chain, pegged 1:1 to USDT through an on-chain liquidity pair.

## Contract

- Address: `0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A`
- BscScan (source public and verified): https://bscscan.com/token/0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A
- Standard: BEP-20
- Compiler: Solidity 0.6.12
- Contract type: BurnableTeamToken

## Tokenomics

- Name: Tether USD Bridged ZED20
- Symbol: USDT.z
- Decimals: 18
- Total supply: 27,500,000,000 (fixed, no mint function)
- Burn: supported
- Owner: single owner, used for metadata updates

## Liquidity

- Pair: USDT.z / USDT on PancakeSwap V2
- Pair address: `0x67410bB69Cf641e5BfF431DA2d32fECEc2271C96`
- Chart: https://dexscreener.com/bsc/0x495aa3581CD27B510f1B3104F20eDeb3fb7B0F4A

## Verification

- Source code public and verified on BscScan (Similar Match, bytecode published by the Team Finance token tool)
- Automated security scanners: 0 risk elements reported

## Repository layout

## Repository layout

- `index.html` — project landing page
- `logo.svg` — project logo
- `docs/status.md` — technical status and roadmap
- `docs/verification.md` — verification record and build parameters
- `docs/security.md` — scanner results and open warnings
- `docs/faq.md` — frequent questions
- `docs/wallets.md` — wallet roles
- `contract/abi.json` — contract ABI
- `contract/BurnableTeamToken.sol` — contract source

## Links

- Website: https://linikermcc.github.io/usdtz/
- Contact: linikermcc@proton.me

## Disclaimer

USDT.z is an independent BEP-20 token and is not issued by Tether. It tracks USDT through its own liquidity pair.
