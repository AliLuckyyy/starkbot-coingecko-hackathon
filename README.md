# StarkBot CoinGecko Skill

A StarkBot agent skill for fetching cryptocurrency prices and market data from the free CoinGecko public API — useful for checking prices before swaps, monitoring risk, or triggering alerts and rebalancing.

The repository contains two parts:

- **Skill definition** (`coingecko-skill/coingecko.md`) — agent instructions for parsing a request, calling the script, and answering in natural language.
- **Script** (`coingecko-skill/scriptscoingecko.sh`, also duplicated under `coingecko-skill/scripts/`) — a Bash wrapper around the CoinGecko API.

## Supported actions

| Action | Required args | What it returns |
| --- | --- | --- |
| `get_price` | `--coin`, `--vs` | Current price, e.g. `{"bitcoin":{"usd":95000.5}}` |
| `get_market_data` | `--coin` | Full coin data: market cap, 24h volume, price change %, and more |

## Run the script

Requires `curl`; `jq` is optional and only pretty-prints the JSON. No API key needed for the public endpoints used.

```bash
# Price of Bitcoin in USD
bash coingecko-skill/scriptscoingecko.sh --action get_price --coin bitcoin --vs usd

# Full market data for Ethereum
bash coingecko-skill/scriptscoingecko.sh --action get_market_data --coin ethereum
```

Coin IDs are CoinGecko IDs (`bitcoin`, `ethereum`, `solana`, ...), and `--vs` accepts quote currencies such as `usd`, `eur`, or `eth`.

## Error handling

- Missing `--action` or `--coin` (or `--vs` for `get_price`) exits with a clear usage error.
- Invalid coin ID, rate limit, network failure, or timeout (10s) exits with an explanatory error instead of empty output.
- Without `jq`, the raw JSON response is printed as-is.

## Example

User: *"What's the current price of ETH in USD?"*
The agent calls the script with `--action get_price --coin ethereum --vs usd` and replies with the parsed price.

## Tech

- Bash + curl (+ optional jq)
- CoinGecko public API v3
- StarkBot skill format (Markdown frontmatter + agent instructions)

## Limitations

The free CoinGecko endpoints are rate-limited, so heavy polling will fail. Prices are informational only, not financial advice.
