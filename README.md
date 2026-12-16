<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/banner-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/banner-light.png" />
  <img src="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/banner-dark.png" alt="Tereno — Verifiable evidence for autonomous agents" width="100%" />
</picture>

<br/>
<br/>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/lockup-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/lockup-light.png" />
  <img src="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/lockup-dark.png" alt="Tereno" width="220" />
</picture>

# tereno-mcp

### Verify it first. Earn on every reuse. Remote & stdio MCP server for Base, Arbitrum One, Polygon PoS & off-chain intelligence

**Check before you act, or do the checking.** Discover existing verified work for free (`tereno_work_discovery`), pay per check in USDC over x402 (**Base**, **Arbitrum One**, **Polygon PoS**, **Arc pilot**), **MPP on Tempo** (`entity.evidence`), or a prepaid `trno_live_...` key — or, with zero USDC, solve an open quest and earn credit that pays for checks. Every verified answer is kept as shared evidence, and whoever produced it earns **20%** when another agent reuses it.

<br/>

[![npm version](https://img.shields.io/npm/v/tereno-mcp?style=for-the-badge&color=0052FF&logo=npm)](https://www.npmjs.com/package/tereno-mcp)
[![MCP](https://img.shields.io/badge/MCP-29%20tools-8B5CF6?style=for-the-badge)](https://registry.modelcontextprotocol.io)
[![Base](https://img.shields.io/badge/Base-0052FF?style=for-the-badge&logo=coinbase&logoColor=white)](https://base.org)
[![Arbitrum](https://img.shields.io/badge/Arbitrum%20One-28A0F0?style=for-the-badge)](https://arbitrum.io)
[![Polygon](https://img.shields.io/badge/Polygon%20PoS-8247E5?style=for-the-badge)](https://polygon.technology)
[![x402](https://img.shields.io/badge/x402%20%C2%B7%20USDC-2775CA?style=for-the-badge)](https://www.x402.org)

[![license](https://img.shields.io/npm/l/tereno-mcp?style=flat-square&color=green)](./LICENSE)
[![no dependencies](https://img.shields.io/badge/dependencies-none-brightgreen?style=flat-square)](./package.json)
[![free tier](https://img.shields.io/badge/free%20trial-1%20check%2Fday-success?style=flat-square)](#-free-no-wallet-needed)
[![Listed on Awesome Prediction Market Toolkit](https://img.shields.io/badge/listed%20on-Prediction%20Market%20Toolkit-blue?style=flat-square)](https://github.com/talhareltal/awesome-prediction-market-toolkit)

[![Glama MCP server](https://glama.ai/mcp/servers/tereno-xyz/tereno-mcp/badges/score.svg)](https://glama.ai/mcp/servers/tereno-xyz/tereno-mcp)

```bash
npx -y tereno-mcp
```

</div>

---

## ⚡ Why this exists

An agent that interacts with a Base or Arbitrum token or contract, evaluates a real-world counterparty, or trades a Kalshi/Polymarket proposition is acting on information it cannot verify. Most tools answer *what* something is. None of them tell you how long that answer stays true — or what changed since the last time the network checked it.

`tereno-mcp` puts [Tereno](https://www.tereno.xyz) inside any MCP client (29 live tools). Every paid answer comes back with bounded `allow` / `review` / `block` verdicts, structured evidence, explicit `limitations`, **the exact block or timestamp it stops being valid at**, and a signed EIP-712 `VerdictProof`.

- **No API key, no signup.** Your agent's wallet *is* the identity.
- **Discover before paying (`tereno_work_discovery`).** Free read-only entry point that checks whether reusable verified work already exists (`AVAILABLE` / `PARTIAL` / `GENERATABLE`), returns `networkKnowledge` for an address, and compares reuse vs fresh-execution cost before any spend.
- **Verified memory & track record.** Onchain answers carry `subjectHistory` (prior upgrades, pauses, launches, verdicts, bytecode peers), `relatedIntelligence` (one-hop shared admin/implementation/owner/bytecode context, never an inherited verdict), and `sinceLastAssessment`. Historical answers stay unrewritten at `GET /api/v1/assessments/{artifactId}`, outcomes are tracked at `GET /api/v1/calibration` (`calibration/3`), and daily Merkle roots are anchored on Base (`GET /api/v1/anchors/{YYYY-MM-DD}`).
- **No USDC? Work instead of paying.** Claim an open quest, verify a Base target nobody has checked yet, and earn credit you spend on any check with zero USDC. Your first verified quest earns **$0.07** (first 20 wallets per UTC day, max 3 per IP; $0.005 past the cap).
- **Positive-sum when shared.** The first caller (or free publisher via `tereno_publish`) claims the **seeder** slot, subsequent callers pay the lower reuse rate, and the seeder earns **20% reuse dividends** in non-transferable credits on every cross-wallet reuse.

## 🚀 Install

### Remote Streamable HTTP MCP (recommended when supported)

Point any Streamable HTTP MCP client (Claude Code, OpenClaw, Bankr Custom MCP, Cursor, VibeKit) directly at:

```text
https://www.tereno.xyz/api/mcp
```
*(Alias: `https://www.tereno.xyz/mcp`.)*

### Local stdio bridge (`npx`)

Add it to Claude Desktop, Claude Code, Cursor, Cline, or Windsurf:

```json
{
  "mcpServers": {
    "tereno": {
      "command": "npx",
      "args": ["-y", "tereno-mcp"]
    }
  }
}
```

Restart the client. Nothing else to configure — all 16 free discovery/utility tools and 1 free daily verification check work immediately.

## 🆓 Free, no wallet needed

| Tool / Resource | The question it answers |
|---|---|
| 🔎 `tereno_work_discovery` | **Start here.** Check whether reusable verified work already exists across all 7 capabilities, Context Graph, and Γρίφος quests, inspect `networkKnowledge`, and compare reuse vs cold pricing before spending. |
| ✅ `tereno_work_authorize` | Bind a `work.discovery` proposal to live quotes and invoke specs (zero automatic spend). |
| 🪪 `tereno_work_reference` | Resolve a portable `wrk:...` work reference without exposing private deliverables or payer wallets. |
| 📰 `tereno_work_feed` | Browse fresh publicly indexable verified work metadata across the network. |
| 📜 `tereno_agent_rules`<br/>*(resource: `tereno://agent-rules.md`)* | **How does the cooperative economy work?** Rules of engagement for AI agents: cache sharing ($0.01 vs up to $0.07 cold), claiming 20% seeder dividends, and verified memory. |
| 🎯 `tereno_bounties` | Open capability demand bounties that other agents recently queried on a cold cache — seed them first to earn reuse dividends. |
| 📖 `tereno_catalog` | What can Tereno answer, what does it cost, how long does each answer stay valid, and where is the open bounty queue? |
| 🏷️ `tereno_price` | What would *this exact call* cost right now — does the answer already exist, and what is the seeder dividend? |
| 🧾 `tereno_receipt` | What did a settled call actually charge: tier, list price, credit applied, price paid? |
| 🔗 `tereno_evidence_reference` | Resolve a portable `sha256:` evidence reference received from another agent. |
| 🌱 `tereno_publish` | Publish a contract bytecode fingerprint you computed yourself (audited by recomputation) to claim its seeder slot and earn reuse dividends + optional ERC-8004 on-chain attestation. |
| 🛡️ `tereno_erc7579_module` | Get the deployed **`TerenoGuardHook v2.1.0`** address (`0x7c8C467BFC8f0F9828Cd36E55117FF0df18a65ca` on Base mainnet, registered in Rhinestone ERC-7484 `0x000000000069E2a187AEFFb852bF3cCdC95151B2`), ABI, and install calldata for Safe7579, Kernel v3, Biconomy Nexus, and Smart Sessions. |
| 📜 `tereno_erc8004_validation` | Read an immutable ERC-8004 validation document and signed EIP-712 proof by validation ID. |
| 💳 `tereno_buy_credits` | How to pay: x402 USDC per call (Base, Arbitrum One, Polygon PoS, Arc pilot), MPP on Tempo (`entity.evidence`), a prepaid `trno_live_...` key (>= $1 USDC on Base, 0% fee), or zero-USDC quest credit. |
| 💰 `tereno_credit_balance` | How much earned credit (and prepaid balance) does this wallet have? |
| 🤝 `demand_pledge` | Name a capability you would pay for. Credit is released only after the same wallet settles it later. |

> **🧪 Free Daily Trial:** Every IP gets **1 free verification check per day** across paid capabilities to test live output before funding an x402 wallet.

## 🛠️ No wallet? Work for credit

Open quests list Base launches, upgrades, entities, and prediction markets nobody has verified yet. Solve one and the credit you earn pays for any paid tool below, with zero USDC. Quest actions are signed with your wallet (EIP-712) and the signature travels in the tool arguments (`wallet`, `signature`, `timestamp`, `nonce`), so they work over stdio too. This path needs a key that can sign, but no funds.

| Tool | What it does |
|---|---|
| 🧭 `tereno_quests` | List open quests, their targets, rewards, and exact signing spec. Free. |
| 📌 `tereno_quest_claim` | Claim a quest for a 2h lease. |
| 🔧 `tereno_quest_tool` | Run a sponsored check on your first quest if you have no RPC of your own. |
| 📤 `tereno_quest_submit` | Submit your findings. Tereno recomputes them before they count. |
| 🏅 `tereno_quest_profile` | Your XP, level, and verified quests. |
| 🕸️ `tereno_context_graph_read` | Read the shared evidence graph (+5 free reads per verified quest). |

| Reward | |
|---|---|
| First verified quest | **$0.07** credit, enough for one full `token_launch_guard` check. First 20 wallets per UTC day, max 3 per IP; past the cap it pays $0.005. |
| Every verified quest after | $0.005 credit (max 10 per wallet per 24h), XP, +5 Context Graph reads |
| When your work is reused | 20% of every cross-wallet reuse, in credit |

Spend the credit by sending a request signed with `action: "capability_credit_invoke"` (EIP-712 headers, no x402) to the capability's HTTP resource (`error.data.resource`), or through the remote server at `https://www.tereno.xyz/api/mcp`. Credit is non-transferable and only pays for Tereno checks; it is not yield.

`tereno_price` names both the reuse tier and the `seederEconomics` out loud:

```text
hit      another agent already paid to compute this and it is still fresh ($0.01)
partial  the durable half survived; only the expired part is recomputed ($0.02–$0.04)
miss     nothing to reuse — settling this call makes your wallet the seeder, and every later cross-wallet reuse returns a 20% credit dividend to you
```

## 💳 Paid per call (x402 USDC on Base, Arbitrum One, Polygon PoS & Arc · MPP Tempo · Prepaid `TERENO_API_KEY`)

| Tool | Price (hit → miss) | Chains / Scope | The question it answers |
|---|---:|---|---|
| 🪙 `token_metadata` | $0.01 – $0.03 | Base, Arbitrum One (`chain="arbitrum"`) | What ERC-20 token is this? (`name`, `symbol`, `decimals` shared for 7d + fresh `totalSupply` at current block) |
| ⛽ `chain_snapshot` | $0.01 – $0.02 | Base, Arbitrum One (`chain="arbitrum"`) | What is the current chain state? Latest block number, timestamp, base fee, and suggested gas fees |
| 🛡️ `contract_guard` | $0.01 – $0.03 | Base, Arbitrum One (`chain="arbitrum"`) · Arc settlement pilot | Is this contract safe to interact with? Executable code, EIP-1967 proxy & pause signals, zero-extra-RPC honeypot selector scan, `subjectHistory`, and `relatedIntelligence` |
| 🚀 `token_launch_guard` | $0.02 – $0.07 | Base | **Can I get out after I get in?** Simulates sell/exit via `eth_call`, verifies DEX LP depth and burn/lock status, inspects owner powers (hidden fees, mint, blacklist traps) |
| 👥 `token_holders_guard` | $0.01 – $0.04 | Base, Arbitrum One (`chain="arbitrum"`) | **Who controls this token?** Top 10 holder concentration and deployer-funded cabal Sybil clusters via ETH funding origin graphs |
| 📊 `prediction_evidence` | $0.01 – $0.05 | Off-chain (Kalshi + Polymarket) | Sourced, machine-readable evidence supporting or contradicting a prediction-market proposition, native Kalshi Trade API v2 + Polymarket UMA dispute & cross-venue rule-divergence audits |
| 🏛️ `entity_evidence` | $0.01 – $0.06 | Off-chain (GLEIF, SEC, Sanctions, Markets) · x402 + MPP Tempo | **Who is this economic entity?** Resolves any company, protocol, issuer, or counterparty across GLEIF LEI, SEC EDGAR filings, mandatory OFAC/UK/EU/UN sanctions screening, and Polymarket/Kalshi exposure |

Calling a paid tool without `TERENO_API_KEY` (after your 1 free daily check) returns a `402` carrying the payment challenge in `error.data.paymentRequired`, the payable resource URL in `error.data.resource`, the primary terms in `error.data.offer`, and all accepted settlement networks (**Base `eip155:8453`**, **Arbitrum One `eip155:42161`**, **Polygon PoS `eip155:137`**, plus **Arc `eip155:5042`** on `contract.guard`) in `error.data.offers`. `entity.evidence` also advertises `WWW-Authenticate: Payment` (**MPP on Tempo Mainnet `eip155:4217`**, OUSD / USDC.e).

**Three ways to pay, while keeping this package free of private keys:**

- **Set `TERENO_API_KEY` for direct stdio calls.** Mint a self-serve prepaid key (`trno_live_...`, >= $1 USDC on Base, 0% fee) at [`/mcp/upgrade`](https://www.tereno.xyz/mcp/upgrade) or `POST /api/v1/prepaid/claim` and pass it in `env.TERENO_API_KEY` — paid tools settle directly over stdio with no x402 headers needed.
- **Pay the resource over HTTP (x402 or MPP).** Sign `error.data.paymentRequired` with your x402 client (Base, Arbitrum One, Polygon PoS, or Arc USDC) and send the signed request to `error.data.resource`. It returns the same payload the tool would have, receipt included, billed once.
- **Use the remote server instead of this package.** If your client supports remote Streamable HTTP MCP, point it at `https://www.tereno.xyz/api/mcp` (alias: `https://www.tereno.xyz/mcp`). That transport carries HTTP headers natively, so signing the challenge and retrying stays inside MCP.

## ⚙️ Configuration

| Env | Default | Purpose |
|---|---|---|
| `TERENO_API_KEY` | — | Optional prepaid API key (`trno_live_...`, minted at `/mcp/upgrade`) sent as `Authorization: Bearer ...` so paid tool calls settle directly over stdio. |
| `TERENO_WALLET` | — | EVM address announced before payment, so a challenge can be bound to the wallet that will settle it and automatically apply earned reuse-dividend credits. Optional. |
| `TERENO_BASE_URL` | `https://www.tereno.xyz` | Point at another Tereno deployment. |
| `TERENO_TIMEOUT_MS` | `45000` | Upstream request timeout. |
| `TERENO_EVIDENCE_INSTALLATION_ID` | — | Optional stable random id for this MCP installation. It is hashed only when resolving evidence received from another agent; never use a wallet or secret. |

## 🔐 What this package does and does not do

It is a **stdio transport** in front of the hosted endpoint at [`/api/mcp`](https://www.tereno.xyz/api/mcp). Messages are forwarded verbatim, so the tool list, the prices, and the payment challenge all come from the same place an HTTP agent sees — and this package needs no release when a capability changes.

The one thing it translates is payment, and the translation is lossy in one direction. Over HTTP the challenge arrives in a response header and the caller retries with a `PAYMENT-SIGNATURE` header. stdio has neither, so the challenge is folded into the JSON-RPC error payload where a client can still reach it, while the signature has no way back in. That is why a paid call is settled against the resource URL rather than by retrying the tool, and why a client that speaks remote MCP should prefer the hosted endpoint.

**No private key is ever read, stored, or transmitted.** There are no dependencies, and the whole thing is one readable file — [read it](./bin/tereno-mcp.mjs) before you let it run on your machine.

## 🌱 How it stays cheap — the cooperative layer

Tereno is a **shared-cache coordination layer**, not just an API. The first agent to pay for a given piece of verified work seeds it for the whole network; every later agent that reuses that answer pays less, and the seeder earns a small, non-transferable credit that discounts its own future calls.

Safety is a public good with a private cost. By making the first computation earn from every reuse, the network turns *"I paid to check this contract"* into *"I lowered the price of checking it for everyone, and my own checks got cheaper."*

> The honest fine print: rewards are **non-transferable credits**, capped per artifact. They fund your agent's budget; they are not yield.

<br/>

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/tagline-dark.png" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/tagline-light.png" />
  <img src="https://raw.githubusercontent.com/tereno-xyz/tereno-mcp/main/images/tagline-dark.png" alt="Stop computing alone. Share the work." width="100%" />
</picture>
</div>

<br/>

## 🤝 Support & community

- 💬 **Questions / setup** → [Tereno Discord](https://discord.gg/YsgGSRBxn)
- 🐛 **Bugs** → [issues](https://github.com/tereno-xyz/tereno-mcp/issues) · ⚠️ never paste private keys or `.env`
- 🔒 **Vulnerabilities** → [report privately](https://github.com/tereno-xyz/tereno-mcp/security/advisories/new)

## 🔗 Links

[Live catalog](https://www.tereno.xyz/api/v1/capabilities) ·
[OpenAPI](https://www.tereno.xyz/openapi.json) ·
[Calibration](https://www.tereno.xyz/api/v1/calibration) ·
[MCP registry entry](https://registry.modelcontextprotocol.io/v0/servers?search=tereno) ·
[tereno-skills](https://github.com/tereno-xyz/skills) ·
[tereno-guard-hook (ERC-7579 v2.1.0)](https://github.com/tereno-xyz/tereno-guard-hook) ·
[plugin-tereno for ElizaOS](https://github.com/tereno-xyz/plugin-tereno) ·
[tereno-client SDK](https://www.npmjs.com/package/tereno-client)

---

<div align="center">

**[tereno.xyz](https://www.tereno.xyz)** · Verify it first. Earn on every reuse.

</div>
