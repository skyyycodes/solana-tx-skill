# Solana Transaction Reliability Skill (`solana-tx-skill`)

A Claude Code / Codex (and any kit-compatible coding agent) **skill** that turns your AI assistant into a specialist at the one thing every Solana builder fights with: **getting transactions to actually land** — reliably, cheaply, and safely — under real, congested network conditions.

> **In one sentence:** a valid, correctly-signed Solana transaction can still silently fail to confirm when the network is busy. Fixing that is not a single setting — it's a *stack* of techniques (priority fees, compute budgeting, a real confirm/retry loop, durable nonces, Jito bundles, and failure decoding). This skill packages that entire stack as concrete, current, copy-pasteable patterns for **both** `@solana/web3.js` (classic) and `@solana/kit` (modern), so your agent applies them correctly every time instead of guessing.

Built to slot cleanly into the [Solana AI Kit](https://github.com/solanabr/solana-ai-kit), following the structure of the reference [solana-game-skill](https://github.com/solanabr/solana-game-skill): a `skill/` folder with a `SKILL.md` entry point that routes to focused, progressively-loaded `.md` files, plus optional `agents/`, `commands/`, and `rules/`, an installer, and runnable, type-checked examples.

---

## Table of contents

- [Why this skill exists](#why-this-skill-exists)
- [Who it's for](#who-its-for)
- [The reliability stack (mental model)](#the-reliability-stack-mental-model)
- [The golden path](#the-golden-path)
- [What's included](#whats-included)
  - [Skill files](#skill-files-progressive-disclosure)
  - [Agents](#agents)
  - [Commands](#commands)
  - [Rules](#rules)
  - [Examples](#examples-real-type-checked-code)
- [How progressive disclosure works](#how-progressive-disclosure-works)
- [Installation](#installation)
- [Usage](#usage)
- [SDK support: web3.js vs kit](#sdk-support-web3js-vs-kit)
- [How this skill was tested](#how-this-skill-was-tested)
- [Design principles](#design-principles)
- [FAQ](#faq)
- [Troubleshooting](#troubleshooting)
- [Glossary](#glossary)
- [Compatibility & requirements](#compatibility--requirements)
- [Repository structure](#repository-structure)
- [Contributing](#contributing)
- [License](#license)

---

## Why this skill exists

"Why won't my transaction land?" is the most common, most cross-cutting, and most under-documented pain in the Solana ecosystem. It hits **everyone**: DeFi swaps, NFT mints, payments, claim flows, trading bots, airdrop distributors, and backend relayers all run into it the moment the network gets busy.

The frustrating part is that the transaction is usually *correct*. It compiles, it simulates, it works on devnet. Then on mainnet during congestion it just… never confirms. The reasons are subtle and scattered across official docs, provider blog posts, and Discord threads:

- The transaction was sent **once** and dropped before reaching the current leader.
- Its **priority fee** was too low (or hardcoded), so the validator's scheduler skipped it.
- Its **compute-unit limit** was left at the default, making it look expensive and easy to drop — or too low, so it ran out of compute.
- Its **blockhash expired** (~60–90s) before it landed, and nothing rebroadcast it.
- The retry logic **wasn't idempotent**, risking a double-spend — or it retried an *on-chain* failure that will never succeed.

No single skill in the ecosystem packages the full, correct solution. AI agents, left to their own devices, tend to emit the naive `sendAndConfirmTransaction(...)` one-liner with a hardcoded fee — exactly the anti-pattern that drops transactions. **This skill fixes that** by giving the agent a precise, current playbook and the guardrails to apply it.

---

## Who it's for

- **Founders & engineers shipping on Solana** who need their swaps/mints/payments to land during launches and volatility.
- **Backend / relayer developers** building services that submit many transactions and need a robust, idempotent send loop.
- **Bot and trading-infra builders** who need MEV protection, atomic execution, and the lowest-latency landing path (Jito).
- **Anyone using a coding agent** (Claude Code, Codex, Cursor, etc.) who wants the agent to *stop emitting fragile sending code* and instead follow production-grade patterns.

You do **not** need to be a transaction-internals expert — that's the point. The skill encodes the expertise.

---

## The reliability stack (mental model)

Every reliable sender is built from these layers. The skill is organized around them, and the agent reads only the layer(s) a given task touches.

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

- **Layer 1 — Priority fee:** bid for block space using a *dynamic, account-aware* fee derived from recent network data, never a hardcoded constant.
- **Layer 2 — Compute budget:** simulate the transaction, measure the compute units it actually consumes, and set a tight limit (plus a small margin). This lowers cost *and* improves scheduler inclusion.
- **Layer 3 — Confirm/retry:** the core. Send and **rebroadcast on an interval**, polling status, until the transaction confirms or its blockhash expires. Retry by rebuilding with a fresh blockhash — idempotently.
- **Layer 4 — Lifetime:** by default a transaction lives ~60–90s (one blockhash). For offline signing or long approval flows, swap in a **durable nonce** so the signed transaction never expires until it lands.
- **Layer 5 — Delivery:** standard RPC is the default. When you need **atomicity** (all-or-nothing across multiple txs) or **MEV/front-running protection**, use a **Jito bundle** instead.
- **Layer 6 — Debug:** when something fails, decode the actual cause (delivery drop vs on-chain error) and fix the right thing instead of blindly retrying.

---

## The golden path

This is the single most important takeaway of the skill. For **any** transaction that must reliably land, apply these steps in order:

1. **Build the instructions** (your program calls, transfers, swaps, etc.).
2. **Estimate the priority fee** from recent network data — account-aware and clamped to a `[floor, ceiling]` with a fallback. *Never* a hardcoded number.
3. **Simulate** the transaction to measure compute units, then **set a tight CU limit** (consumed + ~10–20% margin) and the **CU price** from step 2.
4. **Fetch a fresh blockhash** together with its `lastValidBlockHeight` (from the same RPC call).
5. **Sign** the (versioned) transaction.
6. **Send and rebroadcast in a loop** with `skipPreflight: true`, polling signature status, until the transaction confirms **or** the chain passes `lastValidBlockHeight`.
7. On **expiry**, rebuild with a new blockhash and an escalated fee, then retry — **idempotently** (the same signed bytes always produce the same signature, so resending can never double-execute). On an **on-chain error**, decode it and fix the cause; do not blindly retry.

> If the transaction must be **atomic** with others, or needs **MEV protection**, replace step 6 with a **Jito bundle**.

This sequence is encoded in `SKILL.md`, reinforced in the agents and rules, and implemented as compiling code in [`examples/`](examples).

---

## What's included

### Skill files (progressive disclosure)

The `skill/` folder is the heart of the skill. `SKILL.md` is the entry point/router; each focused file is loaded only when the task needs it (token-efficient).

| File | What it covers in depth |
|------|-------------------------|
| [`SKILL.md`](skill/SKILL.md) | Entry point. The reliability stack, the golden path, a task-routing table, the operating procedure (classify → confirm SDK → pick agent → verify), the default stack, and the two-strike rule. |
| [`priority-fees.md`](skill/priority-fees.md) | How priority fees actually work (CU price × CU limit). Dynamic estimation via RPC `getRecentPrioritizationFees` (account-aware) and Helius `getPriorityFeeEstimate`. Percentile strategy, `[floor, ceiling]` clamping, fallbacks, and fee escalation on retry. Code for both SDKs. |
| [`compute-budget.md`](skill/compute-budget.md) | The 200k-per-ix default and the 1.4M cap. Simulate → read `unitsConsumed` → set a tight limit with margin. The exact fee math. Anchor `preInstructions`. Both SDKs (including kit's `estimateComputeUnitLimitFactory`). Common pitfalls. |
| [`send-and-confirm.md`](skill/send-and-confirm.md) | Why naive sending drops. Blockhash lifetime and `lastValidBlockHeight`. The full rebroadcast loop bounded by expiry. Idempotent retry wrapper with fee escalation. Choosing commitment (`processed`/`confirmed`/`finalized`). Polling vs WebSocket. When to skip preflight. Both SDKs. |
| [`durable-nonces.md`](skill/durable-nonces.md) | When you genuinely need them (offline signing, multisig, scheduled execution). How a nonce account works, creating one, building a durable transaction, the hard rules (`nonceAdvance` first, authority signs, fresh nonce value), and the one-in-flight-per-nonce caveat. |
| [`jito-bundles.md`](skill/jito-bundles.md) | When (and when *not*) to use bundles. How bundles work (≤5 txs, atomic, ordered). Tip accounts (fetched, not hardcoded), dynamic tip sizing, submitting via Block Engine, confirming bundle status, `jito-ts`, regions, and the single-tx fast path. |
| [`kit-vs-web3js.md`](skill/kit-vs-web3js.md) | How to tell which SDK a project uses, a recommendation matrix, a full concept map (same idea, different API), and minimal end-to-end examples for each. Interop guidance at the boundary. |
| [`debugging-failed-tx.md`](skill/debugging-failed-tx.md) | A triage flowchart (delivery vs on-chain), the mandatory `maxSupportedTransactionVersion: 0` rule, an error-code decode table (system + `InstructionError` + Anchor `Custom` codes), and how to read program logs. |
| [`resources.md`](skill/resources.md) | Curated, source-of-truth-first links: official docs, both SDKs, priority-fee APIs, Jito, RPC providers, explorers, and a pinned version reference. |

### Agents

Specialized sub-agents for larger tasks. Routing and models mirror the reference kit's conventions.

| Agent | Model | Purpose |
|-------|-------|---------|
| [`tx-reliability-architect`](agents/tx-reliability-architect.md) | opus | **Designs** the sending strategy: criticality/latency/atomicity assessment, the Jito-vs-RPC decision, fee policy, lifetime choice, confirmation/retry design, observability, and a concrete reliability-design artifact to hand off. |
| [`tx-engineer`](agents/tx-engineer.md) | sonnet | **Implements** and refactors the sender: dynamic fee estimation, simulated CU budgeting, the send/confirm/rebroadcast loop, idempotent retries, durable nonces, and Jito bundles — in whichever SDK the project uses. Refuses to ship the known anti-patterns. |

### Commands

Reusable workflows the agent (or you) can invoke directly.

| Command | What it does |
|---------|--------------|
| [`/diagnose-tx`](commands/diagnose-tx.md) | Given a transaction **signature**, fetches it (with the correct version flag), classifies delivery-vs-on-chain failure, decodes the error and program logs, and reports the root cause plus a concrete fix. |
| [`/tx-health-check`](commands/tx-health-check.md) | **Audits** a codebase's transaction-sending code against the reliability checklist, produces a per-path scorecard (13 checks), and prioritizes the gaps (critical → quick wins) with the prescribed fix for each. |

### Rules

| File | Purpose |
|------|---------|
| [`rules/typescript.md`](rules/typescript.md) | Auto-loadable TypeScript standards for sending code: never hardcode fees/CU limits, bound every retry loop by expiry, idempotent retries, use `VersionedTransaction`, always pass `maxSupportedTransactionVersion`, don't mix the two SDKs' compute-budget APIs, and never swallow errors or fake success. |

### Examples (real, type-checked code)

The [`examples/`](examples) folder contains the patterns as **runnable, compiling code**, type-checked in CI against the current SDKs so the snippets in the docs **cannot silently drift** out of date.

| File | What |
|------|------|
| [`examples/src/reliable-web3js.ts`](examples/src/reliable-web3js.ts) | The full golden path on `@solana/web3.js`: `estimateCuPrice`, `buildWithBudget` (simulate-to-size), `sendAndConfirm` (rebroadcast loop), and `sendWithRetries` (idempotent retry with fee escalation). |
| [`examples/src/reliable-kit.ts`](examples/src/reliable-kit.ts) | The golden path on `@solana/kit`: dynamic fee, `estimateComputeUnitLimitFactory`, prepend budget instructions, sign, and `sendAndConfirmTransactionFactory` with the blockhash-lifetime assertion. |
| [`examples/src/devnet-demo.ts`](examples/src/devnet-demo.ts) | An optional end-to-end live run that lands a real transaction on devnet and prints the explorer link. |

```bash
cd examples
npm install
npm run typecheck   # tsc --noEmit — must pass; proves every pattern compiles
```

---

## How progressive disclosure works

Coding agents have a limited context budget. Loading a giant monolithic guide for every question wastes tokens and dilutes attention. This skill is structured so the agent loads **only what the current task needs**:

1. The agent reads the short `SKILL.md` entry point (always).
2. `SKILL.md` contains a **routing table** mapping the user's intent to one or two focused files.
3. The agent opens only those file(s) — e.g. a "priority fee" question loads `priority-fees.md`, not the Jito or durable-nonce material.
4. For multi-layer tasks (like "make this swap land"), the golden path tells it the small set of files to combine.

This keeps responses fast and focused, and it's exactly the pattern the Solana AI Kit favors. The routing was verified by pointing fresh agents at the installed skill and confirming each request type loads the correct file (see [How this skill was tested](#how-this-skill-was-tested)).

---

## Installation

The skill installs into your agent's skills directory (`~/.claude/skills/solana-tx` by default), with `agents/`, `commands/`, and `rules/` copied alongside, and `CLAUDE.md` placed where your agent reads project/global configuration.

### Quick install (one line)

```bash
curl -fsSL https://raw.githubusercontent.com/skyyycodes/solana-tx-skill/main/setup.sh | bash
```

This downloads [`setup.sh`](setup.sh), which clones the repo to a temp directory and runs `install.sh` with defaults. Inspect it first if you prefer — it's a short, readable shell script.

### Option A — Custom install (recommended for manual setup)

Gives you full control over location and which components to copy.

```bash
git clone https://github.com/skyyycodes/solana-tx-skill
cd solana-tx-skill
./install-custom.sh
```

It interactively asks:
- **Location** — personal (`~/.claude/skills/`) or project (`./.claude/skills/`).
- **Components** — whether to copy `agents/`, `commands/`, and `rules/`.
- **CLAUDE.md placement** — current directory, home `~/.claude/`, or skip.

Non-interactive variants:

```bash
./install-custom.sh --project          # install into the current project's .claude/
./install-custom.sh --path /custom/dir # install into a custom base path
```

### Option B — Standard install (best for automation / CI)

Installs everything with recommended defaults.

```bash
./install.sh        # interactive Y/n confirmation
./install.sh -y     # non-interactive, all defaults
```

**Standard defaults:**
- Skill → `~/.claude/skills/solana-tx`
- `agents/` → `~/.claude/agents/`, `commands/` → `~/.claude/commands/`, `rules/` → `~/.claude/rules/`
- `CLAUDE.md` → `~/.claude/CLAUDE.md` (existing file is backed up to `CLAUDE.md.backup`)

### Install comparison

| Feature | `install.sh` | `install-custom.sh` |
|---------|--------------|---------------------|
| Interactive prompts | Minimal (Y/n) | Full menu |
| Location choice | Default only | Personal / Project / custom path |
| agents/commands/rules | Always included | Choose per component |
| CLAUDE.md placement | `~/.claude/` | Choose (or skip) |
| Best for | Automation, scripts, CI | Manual setup, monorepos |

### Manual install (no script)

```bash
mkdir -p ~/.claude/skills/solana-tx
cp -r skill/* ~/.claude/skills/solana-tx/
cp -r agents/* ~/.claude/agents/        # optional
cp -r commands/* ~/.claude/commands/    # optional
cp -r rules/* ~/.claude/rules/          # optional
cp CLAUDE.md ~/.claude/CLAUDE.md        # optional
```

### Submodule into the kit

```bash
git submodule add https://github.com/skyyycodes/solana-tx-skill skills/solana-tx-skill
```

### Uninstall

```bash
rm -rf ~/.claude/skills/solana-tx
# plus any agents/commands/rules files you copied, and restore CLAUDE.md.backup if needed
```

---

## Usage

Once installed, just talk to your agent naturally. It will route to the right skill file automatically. Representative prompts:

### Make a transaction land

```
"My swap keeps timing out on mainnet during busy periods — make it land reliably."
"Add dynamic priority fees and a compute budget to this transaction."
"Build a send-and-confirm loop that retries safely when the blockhash expires."
```

### Cost & compute

```
"I think I'm overpaying on priority fees — estimate them dynamically instead."
"My transaction fails with 'exceeded compute units' — fix the budget."
```

### Advanced delivery

```
"This mint must be atomic with the setup transaction — use a Jito bundle."
"Protect this swap from sandwich/front-running."
"We sign transactions offline and broadcast later — set up durable nonces."
```

### Debug & audit

```
"Why did transaction <signature> fail?"               →  /diagnose-tx
"Audit our transaction-sending code for reliability." →  /tx-health-check
```

The agent confirms which SDK your project uses (from `package.json`) before writing code, applies the golden path, and runs the relevant verification checklist before declaring the task done.

---

## SDK support: web3.js vs kit

Solana's TypeScript ecosystem currently has two SDKs, and this skill supports both with first-class, side-by-side patterns:

- **`@solana/web3.js` (classic, 1.95+):** the long-standing, class-based library (`Connection`, `Transaction`, `VersionedTransaction`, `PublicKey`). Still the most widely used; most existing codebases and tutorials are on it.
- **`@solana/kit` (modern, formerly "web3.js v2"):** the newer functional, tree-shakeable, type-safe library (`createSolanaRpc`, `pipe`, transaction *messages*, factory functions). Lower bundle size and stronger types; preferred for new projects.

The skill **detects** which one a project uses and writes idiomatic code for it. `kit-vs-web3js.md` provides a full concept-to-concept translation map so the agent never blends the two APIs (a common source of confusing errors). The compute-budget instructions differ between the two (`ComputeBudgetProgram` vs `@solana-program/compute-budget`), and the skill keeps them straight.

> **Version note:** `@solana/kit` has moved fast. The examples are pinned and type-checked against the current major (`6.x`), where the compute-budget estimator is `estimateComputeUnitLimitFactory` and confirming requires asserting the blockhash lifetime on the signed transaction. If you're on an older `2.x`, expect some renamed exports — `kit-vs-web3js.md` and `resources.md` note the differences.

---

## How this skill was tested

Reliability advice is only useful if it's *correct*, so the skill ships with three layers of verification:

1. **Static checks.** All shell installers pass `bash -n`; every relative Markdown link between skill files is resolved and verified to exist; the folder structure matches the reference skill.
2. **Behavioral tests.** Fresh, read-only agents were pointed at the installed skill with realistic prompts ("why won't my tx land?", "make this atomic", "decode this error"). Each was checked to confirm `SKILL.md` routed it to the correct file(s) and that it extracted the right golden-path steps — proving the progressive-disclosure routing works in practice.
3. **Code-accuracy tests.** The [`examples/`](examples) project type-checks every documented pattern (`tsc --noEmit`) against the **real, installed SDKs**. This caught and fixed real API drift in `@solana/kit` 6.x (renamed estimator factory, the required blockhash-lifetime assertion) and keeps the docs honest.

The optional [`devnet-demo.ts`](examples/src/devnet-demo.ts) lands a real transaction on devnet end-to-end (subject to public-faucet funding). The fee-estimation and simulation layers are independently verifiable live against any devnet RPC without a funded key.

---

## Design principles

- **Dynamic, never hardcoded.** Fees come from live network data; CU limits come from simulation. The skill actively refuses hardcoded fee constants.
- **Idempotent by construction.** Retries resend the *same signed bytes* (same signature), so rebroadcasting can never double-execute. Retry loops are always bounded by blockhash/nonce expiry.
- **Decode, don't flail.** A failed transaction is triaged (delivery vs on-chain) and decoded before any retry, so you fix the real cause.
- **Token-efficient.** Progressive disclosure: the agent loads only the layer it needs.
- **Current to the 2026 stack.** kit + `@solana-program/*`, Jito Block Engine, versioned transactions, account-aware fee APIs.
- **Safe & transparent.** No opaque executables — only readable shell installers and Markdown. Nothing runs against your keys without you choosing to run it.

---

## FAQ

**Do I need both SDKs installed?** No. The skill detects whichever your project uses and writes for that one. The `examples/` project installs both only so it can type-check patterns for each.

**Will this guarantee my transaction lands?** Nothing can *guarantee* landing on a permissionless network, but applying the full stack moves you from "frequently dropped under load" to "lands reliably with bounded, idempotent retries" — which is the realistic best case.

**Is a Jito bundle always better?** No. Bundles add a tip and complexity, and only help when you need **atomicity** across transactions or **MEV protection**. For a single ordinary transaction, the standard RPC golden path is simpler and cheaper. `jito-bundles.md` covers exactly when to switch.

**What about durable nonces — should I always use them?** No. They're for transactions that must stay valid far longer than a blockhash's ~60–90s (offline signing, multisig approvals, scheduled jobs). For normal flows, a fresh blockhash plus the rebroadcast loop is correct and simpler.

**Does it work with Anchor?** Yes. Compute-budget instructions go in Anchor `preInstructions`, and the debugging guide decodes Anchor's `Custom` error codes (the 6000+ range) from program logs.

**Is this tied to a specific RPC provider?** No. The patterns work with any RPC. Where a provider offers a better fee oracle (e.g. Helius `getPriorityFeeEstimate`), the skill shows how to use it with a graceful fallback to the generic RPC method.

---

## Troubleshooting

| Symptom | Likely cause | Where the skill helps |
|---------|--------------|-----------------------|
| Tx "times out" / never confirms | Sent once, dropped; no rebroadcast; fee too low | `send-and-confirm.md`, `priority-fees.md` |
| `Transaction simulation failed: exceeded CUs` | CU limit too low | `compute-budget.md` |
| Paying too much in fees | Hardcoded / over-high CU price or limit | `priority-fees.md`, `compute-budget.md` |
| `BlockhashNotFound` / expired | Blockhash stale before send/confirm | `send-and-confirm.md` |
| `getTransaction` returns `null` for a versioned tx | Missing `maxSupportedTransactionVersion: 0` | `debugging-failed-tx.md` |
| Opaque `Custom(6001)` error | Anchor program error code | `debugging-failed-tx.md` |
| Two txs must both succeed or both fail | Need atomicity | `jito-bundles.md` |
| Type errors mixing SDK APIs | web3.js and kit blended | `kit-vs-web3js.md` |

---

## Glossary

- **Priority fee** — an extra, per-compute-unit bid (CU price × CU limit) that raises a transaction's scheduling priority during congestion.
- **Compute unit (CU)** — Solana's unit of execution work; transactions declare a limit and pay per unit.
- **Blockhash / `lastValidBlockHeight`** — a recent blockhash makes a transaction valid for ~60–90 seconds, until the chain passes `lastValidBlockHeight`.
- **Idempotent retry** — resending the identical signed transaction; because the signature is identical, it can land at most once.
- **Durable nonce** — an on-chain value that replaces the blockhash so a signed transaction never expires until it's used.
- **Jito bundle** — an ordered set of ≤5 transactions executed atomically (all-or-nothing) via Jito's Block Engine, with a tip, offering MEV protection.
- **Versioned transaction** — the v0 transaction format supporting Address Lookup Tables; required for many modern flows.
- **Preflight** — the RPC's pre-send simulation; often skipped (`skipPreflight: true`) inside a controlled rebroadcast loop after an explicit simulation.

---

## Compatibility & requirements

- **SDKs:** `@solana/web3.js` 1.95+ and `@solana/kit` 6.x (patterns for both; compiled in [`examples/`](examples)).
- **Runtime for examples:** Node 18+ and npm (only needed if you run/type-check `examples/`).
- **Agents:** Claude Code / Codex and any kit-compatible coding agent.
- **Standalone:** no hard runtime dependency; complements `solana-dev-skill` and infra skills in the Solana AI Kit.

---

## Repository structure

```
solana-tx-skill/
├── skill/
│   ├── SKILL.md                 # entry point + routing table
│   ├── priority-fees.md
│   ├── compute-budget.md
│   ├── send-and-confirm.md
│   ├── durable-nonces.md
│   ├── jito-bundles.md
│   ├── kit-vs-web3js.md
│   ├── debugging-failed-tx.md
│   └── resources.md
├── agents/
│   ├── tx-reliability-architect.md
│   └── tx-engineer.md
├── commands/
│   ├── diagnose-tx.md
│   └── tx-health-check.md
├── rules/
│   └── typescript.md
├── examples/                    # runnable, type-checked patterns
│   ├── src/
│   │   ├── reliable-web3js.ts
│   │   ├── reliable-kit.ts
│   │   └── devnet-demo.ts
│   ├── package.json
│   ├── tsconfig.json
│   └── README.md
├── CLAUDE.md                    # agent configuration
├── install.sh                   # standard installer
├── install-custom.sh            # custom installer
├── LICENSE
└── README.md
```

---

## Contributing

PRs welcome — the bar is **accuracy to the current stack**.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feat/my-improvement`.
3. Make your changes. If you change a documented pattern, update the matching code in [`examples/`](examples) and the relevant `Verify` checklist, and make sure `cd examples && npm run typecheck` still passes.
4. Cite source-of-truth docs for any new claim (see `resources.md`).
5. Open a pull request describing what changed and why.

---

## License

MIT — see [LICENSE](LICENSE).
