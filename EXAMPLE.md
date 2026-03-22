# Example: Tempo MPP Hackathon (41 projects)

Real output from running `/hackathon-scout` against https://tempo-hackathon-projects.vercel.app/

**User context**: Builds x402 micropayment infrastructure, MCP servers, AI agent wallets (Clara), onchain identity (ENS), incentive protocols (Boost). Stack: TypeScript, Cloudflare Workers.

## Generated Rubric

| Dimension | Weight | What it measures |
|-----------|--------|-----------------|
| x402/Micropayment Relevance | 1.5x | Alignment with pay-per-call APIs, x402, micropayment infrastructure |
| MCP/Agent Tooling Fit | 1.5x | Could integrate with or enhance MCP server ecosystem |
| Wallet/Identity Infra | 1.25x | Agent wallet governance, spending controls, onchain identity |
| Technical Depth | 1.0x | Real engineering vs. wrapper/demo |
| Composability | 1.0x | Could plug into existing stack |
| Novel Insight | 1.0x | Introduces a pattern or idea not seen before |

## Results

### Tier 1: "Go look at these now"

| # | Project | Score | Builder | Why it matters |
|---|---------|------:|---------|----------------|
| 1 | **SpendOS** | 36.75 | Tiago Alves (@alvesjtiago), Porto | Your spending-limits system productized as "Ramp/Mercury for AI agents" |
| 2 | **mpp-gateway** | 35.00 | init1 (0xinit), Chicago, works at Avail | Wraps 43 non-MPP APIs into x402-compatible endpoints -- expands your catalog |
| 3 | **Agent Credit Protocol** | 34.50 | Fbartoli (@FloB_Safe), Solutions Architect at Safe | ERC4626 vault gives agents credit lines instead of pre-funded wallets |
| 4 | **mppx-proxy** | 34.25 | Saurabh Chauhan (@saurra3h), India | Purest x402 primitive -- any HTTP API behind micropayments, zero accounts |
| 5 | **MPP Router** | 34.25 | Richie Tan (@richtan0) | Signal402's recommend endpoint, independently built for MPP |
| 6 | **Payload Exchange** | 33.75 | Luis Freitas (@microchipgnu), Lisbon, MCPay creator | Orderbook for agent intents with solver competition -- proven x402+MCP execution |
| 7 | **BotPolice** | 33.75 | Lor3mipsvm (anonymous) | Runtime policy: "may this agent pay this vendor?" -- spending.json as a runtime layer |
| 8 | **Agent Bank / Spire** | 33.25 | Suverenum (US org) | Onchain spending enforcement -- moves trust model from client-side to chain-enforced |
| 9 | **clkd-mppx** | 33.25 | cloaked (@staycloakedxyz) | Stealth addresses for agent wallets -- per-interaction unlinkability |

### Tier 2: "Worth a deeper look"

| # | Project | Score | Builder | Quick take |
|---|---------|------:|---------|------------|
| 10 | mppx-stableyard | 32.25 | Stableyard (@stableyardfi) | Cross-chain settlement: 7 EVM + Solana |
| 11 | human402 | 32.25 | John Chase (@JoohhnnnChase) | Agents pay humans for tasks -- flips x402 |
| 12 | DEX Oracle | 31.75 | Sergio (@Seecoalba), security researcher | Paid real-time orderbook API in Rust |
| 13 | tempo-x402 | 31.50 | compusophy (published Rust crates) | Self-replicating VMs with x402 wallets |
| 14 | Helix | 31.00 | Haimo Bai, San Jose | Self-healing tx infra |
| 15 | Temper Tempo | 30.75 | Enso (@EnsoBuild), Zurich, 12 employees | Tx simulator behind MPP |

### Tier 3: "Interesting but not urgent"

MPP Dynamic Pricing, oboee, GitHub MPP Proxy, Agent Escrow, UnstoppableMPP, Solver as a Service, AgentFindable, Bitget Wallet, mpp-zama, Sardis Guard, ZK Proof Service, PMPP, Dossier, Monitor

### Tier 4: "Skip"

Clocky, mppx-colossus, AgentAds, Anthill, AgentNet, bookfold, TemPetals, Agent Skills, Trenchcoat, Sardis Company Builder, mikuu, World of Geneva

## Key Patterns

1. **Agent spending governance** (SpendOS, BotPolice, Agent Bank) -- 3 independent teams built this. Validated category.
2. **x402 surface area expansion** (mpp-gateway, mppx-proxy, MPP Router) -- infra for making more APIs payable per-call.
3. **Novel wallet primitives** (Agent Credit Protocol, clkd-mppx, PMPP) -- credit lines, stealth addresses, ZK settlement.

## Top Connection Recommendations

- **Luis Freitas / microchipgnu** -- MCPay creator (83 stars). Most proven x402+MCP builder in the hackathon.
- **Fbartoli / Safe** -- Safe architect building agent credit lines. Institutional wallet governance knowledge.
- **0xinit / Avail** -- ML background + Avail infra + 43-API gateway. Also a Claude Code power user.
- **Tiago Alves** -- 16-year GitHub veteran building the same spending governance pattern.
- **cloaked / @staycloakedxyz** -- Stealth addresses for agents. Most novel privacy primitive.
- **compusophy** -- Publishing Rust crates for autonomous x402 nodes. Heavy execution, zero social presence.
