# Resources (Source-of-Truth First)

## Core docs

- [Solana Docs](https://solana.com/docs)
- [RPC API Reference](https://solana.com/docs/rpc)
- [Retrying Transactions (official guide)](https://solana.com/docs/advanced/retry)
- [Transaction Confirmation & Expiration](https://solana.com/docs/advanced/confirmation)
- [Versioned Transactions & Address Lookup Tables](https://solana.com/docs/advanced/lookup-tables)
- [How to optimize compute / request units](https://solana.com/developers/guides/advanced/how-to-request-optimal-compute)

## SDKs

- [@solana/kit (Anza)](https://github.com/anza-xyz/kit) · [Kit docs](https://solana.com/docs/clients/kit)
- [@solana/web3.js (classic, 1.x)](https://github.com/solana-labs/solana-web3.js)
- [@solana-program/compute-budget](https://github.com/solana-program/compute-budget)
- [@solana-program/system](https://github.com/solana-program/system)

## Priority fee APIs

- RPC: [`getRecentPrioritizationFees`](https://solana.com/docs/rpc/http/getrecentprioritizationfees)
- [Helius - Priority Fee API (`getPriorityFeeEstimate`)](https://docs.helius.dev/solana-apis/priority-fee-api)
- [Triton One docs](https://docs.triton.one/)
- [QuickNode - Priority Fee estimation](https://www.quicknode.com/docs/solana)

## Jito (bundles / MEV)

- [Jito Docs](https://docs.jito.wtf/)
- [Low Latency Transaction Send / Bundles API](https://docs.jito.wtf/lowlatencytxnsend/)
- [Tip accounts & tip amounts](https://docs.jito.wtf/lowlatencytxnsend/#tip-amount)
- [`jito-ts` SDK](https://github.com/jito-labs/jito-ts)

## RPC providers (priority-fee + reliable send)

| Provider | URL |
|----------|-----|
| Helius | https://helius.dev/ |
| Triton One | https://triton.one/ |
| QuickNode | https://www.quicknode.com/ |
| Solana public RPC (rate-limited, dev only) | https://api.mainnet-beta.solana.com |

## Explorers (for /diagnose-tx)

- [Solana Explorer](https://explorer.solana.com/)
- [Solscan](https://solscan.io/)
- [SolanaFM](https://solana.fm/)

## Tooling

- [Devnet Faucet](https://faucet.solana.com/)
- [Anchor Errors reference](https://www.anchor-lang.com/docs/errors)

---

## Version reference (June 2026)

| Component | Version |
|-----------|---------|
| @solana/kit | 6.x (verified in `examples/`) |
| @solana/web3.js (classic) | 1.95+ |
| @solana-program/compute-budget | 0.16+ |
| @solana-program/system | 0.12+ |
| jito-ts | latest |
| Node | 20 LTS+ |

> Kit releases frequent major versions. The `examples/` package pins the exact versions these patterns are type-checked against - check there for the current source of truth.

## Quick links

| Resource | URL |
|----------|-----|
| Retry guide | https://solana.com/docs/advanced/retry |
| Confirmation/expiration | https://solana.com/docs/advanced/confirmation |
| getRecentPrioritizationFees | https://solana.com/docs/rpc/http/getrecentprioritizationfees |
| Helius priority fee API | https://docs.helius.dev/solana-apis/priority-fee-api |
| Jito bundles | https://docs.jito.wtf/lowlatencytxnsend/ |
| Compute optimization | https://solana.com/developers/guides/advanced/how-to-request-optimal-compute |
