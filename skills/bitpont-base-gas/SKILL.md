---
name: bitpont-base-gas
description: >
  Use when a user asks whether swapping Base USDC for native ETH on Bitpont
  could restore a gas reserve in a MoonPay wallet. Read-only estimate.
tags: [base, usdc, gas, quotes]
---

# Check an ETH reserve on Base

## Overview

Use MoonPay to check the wallet's Base balances and Bitpont to estimate the ETH a USDC swap could return. First check whether the wallet can pay for the swap itself. ETH received later cannot cover an upfront gas charge.

## Prerequisites

- MoonPay CLI (`npm i -g @moonpay/cli`), already authenticated per [MoonPay auth](../moonpay-auth/), and curl.
- An existing wallet the user selects. Set its public address locally as `ADDRESS`. Never request a seed phrase or export keys.
- Ask for the USDC amount, slippage limit and desired final ETH balance. Get a conservative ETH budget for approval and swap gas from the user or a current wallet estimate. If unknown, leave the result conditional.
- No Bitpont key or wallet connection is needed to get the estimate. The quote uses a fixed example address.

## Commands and workflow

### 1. Check balances on Base

Follow [Check wallet](../moonpay-check-wallet/) to select the wallet. Read balances for that address.

```bash
mp --json token balance list --wallet "${ADDRESS:?Set the selected public address}" --chain base
```

Look in `items[]` for Base USDC at `0x833589fcd6edb6e08f4c7c32d4f71b54bda02913` (case-insensitive, 6 decimals). Use `balance.raw` when available. Exclude USDbC, other chains and wrapped ETH. Confirm the native ETH balance in the wallet if identity or precision is uncertain.

Stop if USDC is short, or native ETH is zero or below the upfront gas budget. Tell the user which balance is missing. If the ETH target is already met, report that first.

### 2. Request an indicative quote

This example uses 10 USDC and 50 basis points of slippage. For another request use the exact USDC input in six-decimal base units and the agreed `slippageBps`. Keep the example address unchanged. Never forward a MoonPay wallet address, balance report or credential to Bitpont.

```bash
curl -fsS --max-time 25 -H 'Content-Type: application/json' --data '{"network":"base","from":"0x833589fcd6edb6e08f4c7c32d4f71b54bda02913","to":"0x0000000000000000000000000000000000000000","amount":"10000000","wallet":"0x1111111111111111111111111111111111111111","slippageBps":50}' 'https://www.bitpont.com/api/v1/quotes/evm-swap'
```

Require `state` to be `available`. Check `data.network` is `base`, both token addresses match the request, `data.to.isNative` is true, the amount and slippage match and `data.expiresAt` (Unix milliseconds) is in the future. In `data.routes`, use the entry with `id` equal to `kyber`.

### 3. Check the target

Calculate in integer wei. Add `minOut` to the current native ETH balance and subtract the gas budget once. Compare this estimate with the requested final balance. Show the difference, expected and minimum ETH (18 decimals), [Bitpont fee](https://www.bitpont.com/fees/) from `expectedFeeBaseUnits` in USDC (6 decimals), gas budget and expiry. A provider's USD gas estimate can be incomplete.

If requested, share the [Base USDC to ETH screen](https://www.bitpont.com/swap/base/usdc/eth/) for a fresh quote in a compatible wallet. Only the pair is preset. Wallet compatibility and execution require separate review. Stop here. Never run a swap, transfer funds or sign.

## Examples

A user has 12 USDC and 0.0004 ETH on Base. They ask whether swapping 10 USDC on Bitpont at 0.5% slippage could restore a 0.005 ETH reserve.

1. With an illustrative gas budget of 0.0001 ETH, both starting balances pass.
2. Suppose the minimum output is 0.0045 ETH. The result after gas would be 0.0048 ETH, short by 0.0002 ETH. Report the shortfall even if the expected output looks sufficient.
3. With zero starting ETH, stop at step 1 even if the quoted output would exceed the target.

## Error handling

- If the wallet read fails, check authentication and network selection. Missing or ambiguous amounts require wallet confirmation.
- If the [quote](https://www.bitpont.com/developers/quotes/) is unavailable, expired or missing the route or minimum, report that the target is unverified. Keep the requested amount and slippage unchanged.
- The example address is for estimation only. Never reuse it as a recipient or prepare a transaction from this response.

## Related skills

- [MoonPay auth](../moonpay-auth/) for setup.
- [Check wallet](../moonpay-check-wallet/) for wallet selection and balances.
