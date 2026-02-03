---
name: etherscan
description: Query smart contract ABIs and source code from Etherscan across 60+ EVM chains. Use when you need to get a contract's ABI, verified source code, or contract metadata. Supports Ethereum, Polygon, Arbitrum, Base, Optimism, BSC, and many more chains via chain ID.
---

# Etherscan API

Query contract data across 60+ EVM chains using a single API key.

## Authentication

All requests require:
```
&apikey=$ETHERSCAN_API_KEY
```

Get your free API key at https://etherscan.io/myapikey

## Get Contract ABI

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=CHAIN_ID&module=contract&action=getabi&address=CONTRACT_ADDRESS&apikey=$ETHERSCAN_API_KEY"
```

**Example (USDC on Ethereum):**
```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY"
```

## Get Contract Source Code

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=CHAIN_ID&module=contract&action=getsourcecode&address=CONTRACT_ADDRESS&apikey=$ETHERSCAN_API_KEY"
```

Returns: source code, compiler version, optimization settings, constructor arguments.

## Common Chain IDs

| Chain | ID | Chain | ID |
|-------|-----|-------|-----|
| Ethereum | 1 | Arbitrum One | 42161 |
| Polygon | 137 | Base | 8453 |
| Optimism | 10 | BSC | 56 |
| Avalanche | 43114 | Linea | 59144 |
| Blast | 81457 | Scroll | 534352 |
| Gnosis | 100 | Mantle | 5000 |
| Celo | 42220 | Moonbeam | 1284 |

**Testnets:**
| Chain | ID |
|-------|-----|
| Sepolia | 11155111 |
| Polygon Amoy | 80002 |
| Arbitrum Sepolia | 421614 |
| Base Sepolia | 84532 |

Full list: https://docs.etherscan.io/supported-chains

## Check if Contract is Verified

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=CONTRACT_ADDRESS&apikey=$ETHERSCAN_API_KEY" | jq -r '.status'
```

- `"1"` = verified
- `"0"` = not verified (result will contain error message)

## Response Format

**Success:**
```json
{
  "status": "1",
  "message": "OK",
  "result": "[{\"type\":\"function\",\"name\":\"transfer\",...}]"
}
```

**Error (not verified):**
```json
{
  "status": "0",
  "message": "NOTOK",
  "result": "Contract source code not verified"
}
```

## Parse ABI to Get Functions

```bash
curl -s "https://api.etherscan.io/v2/api?chainid=1&module=contract&action=getabi&address=0xA0b86991c6218b36c1d19D4a2e9Eb0cE3606eB48&apikey=$ETHERSCAN_API_KEY" \
  | jq -r '.result' | jq '[.[] | select(.type=="function") | .name]'
```

## Rate Limits

- Free tier: 5 calls/second
- Standard: 10 calls/second
- Pro plans: higher limits

## Tips

- Always use chain ID, not chain name
- ABI is returned as a JSON string inside `result` — parse it with `jq -r '.result' | jq '.'`
- For unverified contracts, ABI won't be available — consider using interface detection or decompilation tools
- The V2 API works across all supported chains with one key
