# hackathon-scout

A [Claude Code](https://claude.ai/claude-code) skill that evaluates hackathon projects against **your** work and interests.

Feed it a gallery URL. It reads your context, builds a personalized scoring rubric, fans out parallel agents to score every project, enriches builders via GitHub + web search, and returns tiered rankings with "who to connect with" recommendations.

41 projects ranked in 4 minutes. $0.08 in API calls.

## What you get back

- Personalized rankings based on your actual stack and interests
- Builder profiles (name, company, GitHub, Twitter, prior art)
- Tiered recommendations (Tier 1: "go look now" through Tier 4: "skip")
- Themes and patterns across top projects
- "Who to connect with" -- specific, actionable reasons tied to your work

## How it works

1. **Fetches** the hackathon gallery page
2. **Reads your context** -- CLAUDE.md, memory files, current project -- to understand what you build and care about
3. **Generates a rubric** with 6 weighted scoring dimensions tailored to your work (not generic criteria)
4. **Spins up parallel agents** to score every project against your rubric (~10 projects per agent)
5. **Enriches top builders** via GitHub API (free) and Exa web search (~$0.01/query)
6. **Compiles** tiered rankings with builder spotlights and connection recommendations

The same skill produces completely different rankings for different people. A frontend React dev gets different top projects than a smart contract engineer.

## Install

### Option 1: Clone into your skills directory

```bash
git clone https://github.com/bflynn4141/hackathon-scout.git ~/.claude/skills/hackathon-scout
```

### Option 2: Copy the file manually

```bash
mkdir -p ~/.claude/skills/hackathon-scout
curl -o ~/.claude/skills/hackathon-scout/SKILL.md \
  https://raw.githubusercontent.com/bflynn4141/hackathon-scout/main/SKILL.md
```

## Usage

In Claude Code:

```
/hackathon-scout https://some-hackathon-gallery.com
```

Or just say:

```
"Score these hackathon projects against my work: https://..."
```

The skill will ask you to confirm the rubric before scoring, so you can adjust dimensions if needed.

## Requirements

- [Claude Code](https://claude.ai/claude-code) (the CLI)
- `gh` CLI (for free GitHub profile lookups)
- **Optional**: [AgentCash](https://agentcash.dev) MCP server for Exa web search enrichment (~$0.05-0.08 per run). Without it, the skill still works -- it just skips the web search enrichment step.

## Cost

| Step | Tool | Cost |
|------|------|------|
| Fetch gallery | WebFetch | Free |
| Build rubric | Context reading | Free |
| Score batches | Parallel agents | Free |
| GitHub profiles | `gh api` | Free |
| Web search (optional) | Exa via AgentCash | ~$0.01/query |
| **Total** | | **$0.05-0.10** |

## Example output

See [EXAMPLE.md](./EXAMPLE.md) for a real run against the [Tempo MPP Hackathon](https://tempo-hackathon-projects.vercel.app/) (41 projects).

## How context personalization works

The skill reads your Claude Code context to build the rubric:

- **`~/.claude/CLAUDE.md`** -- your global instructions, project descriptions, stack preferences
- **Memory files** -- `~/.claude/projects/*/memory/` for ongoing initiatives and decisions
- **Current directory** -- `package.json`, `README.md`, etc. for the project you're in

If your context is thin, it'll interview you first: "What are you working on? What tech stack? What problems interest you?"

The rubric dimensions are generated from this context. For example:

| If you work on... | Your rubric might include... |
|---|---|
| Web3 + micropayments | "x402/Micropayment Relevance (1.5x)" |
| React frontend | "UI/UX Innovation (1.5x)" |
| ML infrastructure | "Model Serving Fit (1.5x)" |
| DevOps/platform | "CI/CD Integration (1.5x)" |

## License

MIT
