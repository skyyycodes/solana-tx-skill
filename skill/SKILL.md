---
name: solana-tx
description: Land Solana transactions reliably. The definitive playbook for getting transactions confirmed under real network conditions - dynamic priority fees, compute-unit budgeting, send/confirm/retry loops, durable nonces, Jito bundles, and failure debugging. Covers both @solana/web3.js (classic) and @solana/kit (modern). Use whenever transactions are dropping, timing out, "not landing", costing too much, or need MEV protection. Complements solana-dev-skill (programs, frontend) by owning the client-side reliability layer.
user-invocable: true
---

# Solana Transaction Landing & Reliability Skill

> **The problem this owns:** "Why won't my transaction land?" On Solana, a valid, well-formed transaction can still silently fail to confirm during congestion. The fix is a stack of techniques - right priority fee, tight compute budget, correct blockhash/confirmation handling, retries, and (when needed) Jito bundles. This skill packages that stack as concrete, current, copy-pasteable patterns.

> **Complements**: [solana-dev-skill](https://github.com/solana-foundation/solana-dev-skill) (programs, frontend, testing) and infra skills (Helius, Triton). This skill is standalone - it has no hard dependency - and focuses purely on the **client-side transaction lifecycle**.

## What This Skill Is For

Use this skill when the user is dealing with:

### Transactions not landing
- "My transaction times out / never confirms"
- "TransactionExpiredBlockheightExceededError"
- Intermittent drops during high network load
- Mints, swaps, claims, or payments that fail under load

### Fees & cost
- Setting priority fees correctly (not too low, not overpaying)
- Estimating fees dynamically per-transaction
- Reducing transaction cost via tight compute-unit limits

### Confirmation & retries
- Designing a robust send → confirm → rebroadcast loop
- Choosing confirmation commitment (`processed`/`confirmed`/`finalized`)
- Polling vs WebSocket confirmation
- Handling blockhash expiry safely (no double-spends)

### Advanced delivery
- Jito bundles for atomic, all-or-nothing execution
- MEV protection / front-running resistance
- Durable nonces for offline signing and long-lived transactions

### Debugging
- Decoding a failed transaction signature
- Reading simulation logs and program error codes
- Diagnosing "why did this specific tx fail?"

> **Not in scope (delegate):** on-chain program logic → solana-dev-skill; wallet UI/connection → solana-dev-skill frontend; trading strategy → Jupiter/DeFi skills. This skill owns how a transaction gets from `sign()` to `confirmed`.

## The Reliability Stack (mental model)

Every reliable sender is built from these layers. Read the linked file when you touch that layer.

```
┌──────────────────────────────────────────────────────────────┐
│  6. DEBUG          Decode failures, read logs, fix root cause  │  → debugging-failed-tx.md
├──────────────────────────────────────────────────────────────┤
│  5. DELIVERY       Standard RPC send  |  Jito bundle (atomic)  │  → jito-bundles.md
├──────────────────────────────────────────────────────────────┤
│  4. LIFETIME       Blockhash (default) | Durable nonce (long)  │  → durable-nonces.md
├──────────────────────────────────────────────────────────────┤
│  3. CONFIRM/RETRY  Send loop, rebroadcast, confirm strategy    │  → send-and-confirm.md
├──────────────────────────────────────────────────────────────┤
│  2. COMPUTE BUDGET Simulate → set tight CU limit               │  → compute-budget.md
├──────────────────────────────────────────────────────────────┤
│  1. PRIORITY FEE   Estimate dynamically, set CU price          │  → priority-fees.md
└──────────────────────────────────────────────────────────────┘
        (Choose your SDK first → kit-vs-web3js.md)
```

## The Golden Path (do this every time)

For any transaction that must reliably land, apply these steps in order. This is the single most important takeaway of the skill.

1. **Build the instructions** (your program/transfer/swap calls).
2. **Estimate the priority fee** from recent network data, not a hardcoded constant. → [priority-fees.md](priority-fees.md)
3. **Simulate** to measure compute units, then **set a tight CU limit** (consumed + ~10% margin) and the **CU price** from step 2. → [compute-budget.md](compute-budget.md)
4. **Fetch a fresh blockhash** with its `lastValidBlockHeight`. → [send-and-confirm.md](send-and-confirm.md)
5. **Sign** the (versioned) transaction.
6. **Send + rebroadcast in a loop** with `skipPreflight: true`, polling status, until confirmed **or** blockheight exceeded. → [send-and-confirm.md](send-and-confirm.md)
7. On expiry, **rebuild with a new blockhash and retry** (idempotently). On other errors, **decode and fix**. → [debugging-failed-tx.md](debugging-failed-tx.md)

> If a transaction *must* be atomic with others, or needs MEV protection, replace step 6 with a **Jito bundle**. → [jito-bundles.md](jito-bundles.md)

## Operating Procedure

### 1. Classify the request

| User signal | Primary skill file |
|-------------|--------------------|
| "tx not landing / times out / dropped" | [send-and-confirm.md](send-and-confirm.md) |
| "priority fee / how much to pay / overpaying" | [priority-fees.md](priority-fees.md) |
| "out of compute / CU / 0x... too large" | [compute-budget.md](compute-budget.md) |
| "atomic / bundle / MEV / front-run / sandwich" | [jito-bundles.md](jito-bundles.md) |
| "offline sign / nonce / blockhash expires too fast" | [durable-nonces.md](durable-nonces.md) |
| "why did tx <sig> fail / decode this error" | [debugging-failed-tx.md](debugging-failed-tx.md) |
| "web3.js vs kit / which SDK / migrate" | [kit-vs-web3js.md](kit-vs-web3js.md) |
| "RPC provider / Helius / fee API / endpoints" | [resources.md](resources.md) |

### 2. Confirm the SDK before writing code

The two SDKs have completely different APIs. **Always confirm which one the project uses** (check `package.json` for `@solana/web3.js` vs `@solana/kit`). Default to the one already present; for greenfield, recommend `@solana/kit`. → [kit-vs-web3js.md](kit-vs-web3js.md)

### 3. Pick the right agent (optional, for larger tasks)

| Task | Agent | Model |
|------|-------|-------|
| Design a sender / reliability architecture, choose Jito vs RPC, review under-load strategy | [tx-reliability-architect](../agents/tx-reliability-architect.md) | opus |
| Implement/refactor a send-and-confirm module, fee logic, retries | [tx-engineer](../agents/tx-engineer.md) | sonnet |

### 4. Verify before declaring done

- [ ] Priority fee is **dynamic**, never a hardcoded magic number
- [ ] Compute unit limit is **simulated**, not left at the 200k-per-ix default
- [ ] `lastValidBlockHeight` is tracked and respected (no infinite retry)
- [ ] Retries are **idempotent** (same blockhash = same signature = safe to resend)
- [ ] Confirmation uses an explicit commitment matching the use case
- [ ] Failure paths decode the error instead of swallowing it

## Commands

| Command | Description |
|---------|-------------|
| [/diagnose-tx](../commands/diagnose-tx.md) | Given a transaction signature, fetch it, decode logs and error codes, and explain the root cause + fix |
| [/tx-health-check](../commands/tx-health-check.md) | Audit a codebase's send/confirm code against the reliability checklist and report gaps |

## Agents

| Agent | Purpose |
|-------|---------|
| [tx-reliability-architect](../agents/tx-reliability-architect.md) | Designs sending strategy: fee policy, retry/confirm design, Jito-vs-RPC decision, under-load behavior |
| [tx-engineer](../agents/tx-engineer.md) | Implements and refactors the sender: fee estimation, CU budgeting, send/confirm loops, bundles |

## Progressive Disclosure (read when needed)

### Core lifecycle
- [priority-fees.md](priority-fees.md) - Dynamic fee estimation: `getRecentPrioritizationFees`, Helius/Triton APIs, percentile strategy, account-aware fees
- [compute-budget.md](compute-budget.md) - Simulate to size CU limit, set CU price, the fee math, common pitfalls
- [send-and-confirm.md](send-and-confirm.md) - Blockhash lifetime, the rebroadcast loop, confirmation strategies, idempotent retries
- [durable-nonces.md](durable-nonces.md) - Offline signing and long-lived transactions with durable nonce accounts

### Advanced delivery
- [jito-bundles.md](jito-bundles.md) - Atomic bundles, tips, tip accounts, regions, MEV protection, when (not) to use

### Cross-cutting
- [kit-vs-web3js.md](kit-vs-web3js.md) - Choosing/translating between `@solana/web3.js` and `@solana/kit`
- [debugging-failed-tx.md](debugging-failed-tx.md) - Simulation, log reading, error-code decode table, a triage flowchart
- [resources.md](resources.md) - RPC providers, fee APIs, docs, version reference

---

## Default Stack (June 2026)

| Layer | Choice |
|-------|--------|
| Modern SDK | `@solana/kit` 6.x + `@solana-program/compute-budget` |
| Classic SDK | `@solana/web3.js` 1.95+ (`VersionedTransaction`) |
| Fee source | RPC `getRecentPrioritizationFees`, or Helius `getPriorityFeeEstimate` |
| Bundles | Jito Block Engine + `jito-ts` |
| Confirmation | Custom send loop + `getSignatureStatuses` polling (don't rely on `confirmTransaction` alone) |

> **Two-strike rule:** if the same transaction fails to land twice after applying the golden path, STOP guessing - run [/diagnose-tx](../commands/diagnose-tx.md) on the signature and fix the actual root cause before retrying differently.
