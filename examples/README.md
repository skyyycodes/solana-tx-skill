# Examples — runnable, type-checked reference code

These are the [solana-tx-skill](../README.md) patterns as **real, compiling code** against the current SDKs. They serve two purposes:

1. **Proof the skill's snippets are accurate** — `npm run typecheck` compiles them against the real `@solana/web3.js`, `@solana/kit`, and `@solana-program/compute-budget`. If an API drifts, CI breaks.
2. **Drop-in starting points** — copy `reliable-web3js.ts` or `reliable-kit.ts` into your project.

## Files

| File | Skill layers | SDK |
|------|--------------|-----|
| [`src/reliable-web3js.ts`](src/reliable-web3js.ts) | priority fee → compute budget → send/confirm/retry (full golden path) | `@solana/web3.js` |
| [`src/reliable-kit.ts`](src/reliable-kit.ts) | priority fee → compute budget → send/confirm | `@solana/kit` |
| [`src/devnet-demo.ts`](src/devnet-demo.ts) | end-to-end live run on devnet | `@solana/web3.js` |

## Type-check (no keys, no network)

```bash
cd examples
npm install
npm run typecheck    # tsc --noEmit — proves every pattern compiles
```

## Live devnet run (optional, the end-to-end proof)

```bash
# 1. Create + fund a throwaway devnet keypair
solana-keygen new -o devnet.json
solana airdrop 1 "$(solana address -k devnet.json)" --url devnet

# 2. Land a real transaction via the reliable sender
SECRET_KEY="$(cat devnet.json)" RPC_URL="https://api.devnet.solana.com" npm run devnet
# -> prints an explorer.solana.com link to the confirmed tx
```

It sends a 1000-lamport self-transfer (nets to just the fee) through `sendWithRetries`, exercising the dynamic fee, simulated compute budget, and the rebroadcast/confirm loop.

> Never commit `devnet.json` or any secret key — `.gitignore` already excludes `*-keypair.json` and common key files. Use a throwaway devnet key only.
