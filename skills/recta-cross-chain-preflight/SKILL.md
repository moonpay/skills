---
name: recta-cross-chain-preflight
description: >
  Use right before moving USDC or USDT from one chain to another (before `mp token bridge`), to see what the transfer
  will cost in all and whether Recta proves a cheaper route for that exact transfer. One free call: no API key, no
  payment, nothing signed or moved by the check itself.
tags: [bridge, cross-chain, usdc, usdt, fees, preflight]
---

# Recta Cross-Chain Preflight

## Overview

Recta compares bridge routes for one exact transfer (networks, token, amount, sender) and answers in a few seconds
with the total cost of your route, its arrival time, and whether a cheaper route is proven. The check is free. If you
take the cheaper route, Recta's fee is exactly 5 % of the saving it verifies on chain, and nothing when there is no
saving. Until 2027-01-04 00:00 UTC the cheaper route is also free.

## Prerequisites

- MoonPay CLI installed: `npm i -g @moonpay/cli`
- Authenticated: `mp login --email <email>` → `mp verify --email <email> --code <code>` (see moonpay-auth)
- An EVM wallet in the CLI: `mp wallet list` (create one with `mp wallet create --name <name>` if needed)
- `curl`
- No Recta account or API key. 20 free checks a day per IP address.

## Commands

```bash
# Your sender address
mp wallet list

# The check (one call)
curl -s -X POST https://api.recta.build/v1/preflight \
  -H 'content-type: application/json' \
  -d '{"source_network":"base","destination_network":"arbitrum","source_asset":"USDC","amount":"1000","sender":"<your 0x address>"}'

# Only if you take Recta's free route: get its transactions
curl -s -X POST https://api.recta.build/v1/golden-corridor/free-route \
  -H 'content-type: application/json' \
  -d '<execute_via_recta.body_to_sign from the check, with your own sender and recipient>'

# Send each returned transaction from your wallet
mp transaction prepare --chain <source chain> --sender <your 0x address> --to <to> --data <calldata> --value <value_wei>
mp transaction sign --wallet <wallet-name> --chain <source chain> --transaction <serializedTx>
mp transaction send --chain <source chain> --transaction <signed transaction> --message "Recta route"
```

## Workflow

1. Before any cross-chain USDC or USDT transfer, get your address with `mp wallet list`.
2. Run the check with `source_network`, `destination_network`, `amount` (whole tokens: `"1000"` is 1,000 USDC),
   `source_asset` (USDC if absent) and your `sender`. Optional: `baseline_provider`, the route you would otherwise use
   (LI.FI if absent).
3. Read `outcome`:
   - `SAVING_FOUND`: a cheaper route is proven. `via_recta` gives the saving, Recta's fee and what you keep.
   - `NO_SAVING`, `NOT_PROVEN` or `NO_SAVING_EXPECTED`: keep your own route and bridge with `mp token bridge` as
     usual (see moonpay-swap-tokens). Nothing is owed.
4. If you want the cheaper route, take `execute_via_recta.body_to_sign`, put your own `sender` and the real
   `recipient`, and POST it unsigned to `execute_via_recta.free_route.url`.
5. The answer's `artifact.transactions` lists the transactions in order (an approval first when needed). For each
   one, run `mp transaction prepare` with its `to`, `calldata` and `value_wei` unchanged, then `mp transaction sign`
   with the returned `serializedTx`, then `mp transaction send`. Send them in order, and prepare the next one only
   after the previous one is confirmed. All of them must be sent before `artifact.commercial_expiry_unix`.
6. Check arrival on the destination chain with `mp token balance list --wallet <address> --chain <destination>`.

After 2027-01-04 the cheaper route needs a signed request instead of the free route: follow
`execute_via_recta.how` in the check's answer.

## Example

```bash
mp wallet list
# → main  0xYourAddress

curl -s -X POST https://api.recta.build/v1/preflight -H 'content-type: application/json' \
  -d '{"source_network":"base","destination_network":"arbitrum","amount":"1000","sender":"0xYourAddress"}'
# → "outcome": "SAVING_FOUND", "your_route": { "total_cost_usdc": { "low_usdc": ..., "high_usdc": ... } },
#   "via_recta": { "saving_usdc": ..., "recta_fee_usdc": ..., "you_keep_usdc": ... }
# Figures change with the market; the check gives today's.
```

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `422` with a reason | A field is missing or not covered (same-chain swap, native ETH/SOL, unsupported network) | Read the reason; keep your own route |
| `429 TRIAL_LIMIT_REACHED` | More than 20 checks today from this IP | Bridge with your own route; check again tomorrow |
| `503 CAPTURE_FAILED_CLOSED` | Recta could not read the chain safely just now | Retry once in a minute, or keep your own route |
| `SENDER_REQUIRED` on the free route | `sender` missing or a placeholder | Put your own address from `mp wallet list` |
| `401 Unauthorized` from `mp` | MoonPay session expired | Run `mp login` → `mp verify` |

## Security

- Recta never asks for a private key, a direct transfer to Recta, or an approval to Recta. Never run
  `mp wallet export` for this skill.
- Send only transactions to the addresses returned in `artifact.transactions`, from your own `sender`.
- Never relax your own slippage or recipient checks because a cheaper route was found.
- Coverage and full details: https://api.recta.build/llms.txt

## Related Skills

- [moonpay-auth](../moonpay-auth/): login and wallets
- [moonpay-check-wallet](../moonpay-check-wallet/): balances before and after
- [moonpay-swap-tokens](../moonpay-swap-tokens/): `mp token bridge`, your own route
