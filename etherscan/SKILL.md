---
name: etherscan
description: Query smart contract ABIs and verified source code from Etherscan across 60+ EVM chains. Use when working with smart contracts and you need to get a contract's ABI for function calls, fetch verified source code for analysis, check if a contract is verified, or look up contract metadata like compiler version and constructor arguments. Supports Ethereum, Polygon, Arbitrum, Base, Optimism, BSC, Linea, Scroll, Berachain, and many more via chain ID parameter.
license: MIT
metadata:
  author: 0xbits
  version: "1.0"
---

# Etherscan API

Query contract data across 60+ EVM chains using a single API key with the V2 API.

## Authentication

Set `ETHERSCAN_API_KEY` environment variable. Get a free key at https://etherscan.io/myapikey

All requests append `&apikey=$ETHERSCAN_API_KEY`.

## Get Contract ABI

Fetch the ABI JSON for a verified contract:

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY"
```

Parse the ABI (it's a JSON string inside `result`):

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY" | jq -r '.result' | jq '.'
```

Extract function names:

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY" | jq -r '.result' | jq '[.[] | select(.type=="function") | .name]'
```

## Get Contract Source Code

Fetch verified source, compiler settings, and constructor args:

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getsourcecode&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY"
```

Returns: `SourceCode`, `ContractName`, `CompilerVersion`, `OptimizationUsed`, `Runs`, `ConstructorArguments`, `EVMVersion`, `Library`, `LicenseType`.

## Check Verification Status

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=CONTRACT&apikey=$ETHERSCAN_API_KEY" | jq -r '.status'
```

- `"1"` = verified
- `"0"` = not verified

## Chain IDs

### Mainnets (Free Tier)

| Chain | ID | Chain | ID |
|-------|-----|-------|-----|
| Ethereum | 1 | Arbitrum One | 42161 |
| Polygon | 137 | Arbitrum Nova | 42170 |
| Linea | 59144 | Blast | 81457 |
| Gnosis | 100 | Celo | 42220 |
| Mantle | 5000 | Moonbeam | 1284 |
| Moonriver | 1285 | Scroll | 534352 |
| Fraxtal | 252 | BitTorrent | 199 |
| XDC | 50 | opBNB | 204 |
| Taiko | 167000 | ApeChain | 33139 |
| World | 480 | Sonic | 146 |
| Unichain | 130 | Abstract | 2741 |
| Berachain | 80094 | Swellchain | 1923 |
| Monad | 143 | HyperEVM | 999 |
| Katana | 747474 | Sei | 1329 |
| Stable | 988 | Plasma | 9745 |

### Mainnets (Paid Tier Only)

| Chain | ID |
|-------|-----|
| BNB Smart Chain | 56 |
| Base | 8453 |
| Optimism | 10 |
| Avalanche | 43114 |

### Testnets

| Chain | ID | Chain | ID |
|-------|-----|-------|-----|
| Sepolia | 11155111 | Holesky | 17000 |
| Polygon Amoy | 80002 | Arbitrum Sepolia | 421614 |
| Base Sepolia | 84532 | OP Sepolia | 11155420 |
| Linea Sepolia | 59141 | Blast Sepolia | 168587773 |
| Scroll Sepolia | 534351 | Mantle Sepolia | 5003 |

Full list: https://docs.etherscan.io/supported-chains

## Response Format

**Success:**
```json
{"status": "1", "message": "OK", "result": "[{\"type\":\"function\",...}]"}
```

**Not verified:**
```json
{"status": "0", "message": "NOTOK", "result": "Contract source code not verified"}
```

## Rate Limits

- Free: 5 calls/second
- Standard: 10 calls/second

## Tips

- Use chain ID (number), not chain name
- ABI is a JSON string — parse with `jq -r '.result' | jq '.'`
- For proxy contracts, the ABI might be the proxy's, not the implementation's
- V2 API works across all chains with one key
