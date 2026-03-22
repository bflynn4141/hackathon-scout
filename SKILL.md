---
name: hackathon-scout
description: Evaluate hackathon projects against YOUR work and interests. Feed it a gallery URL and get personalized rankings, builder profiles, and connection recommendations. Use when someone says "hackathon scout", "evaluate projects", "score hackathon", "which projects are relevant", "hackathon radar", or "/hackathon-scout".
---

# Hackathon Scout — Personalized Project Radar

Point this at any hackathon gallery and it tells you which projects matter to YOU — scored against your actual work, enriched with builder profiles, and ranked by relevance.

## Philosophy

> "Hackathon galleries are 90% noise. Your time is the filter."

Most hackathon projects won't matter to you. This skill builds a scoring rubric from YOUR context (what you build, what you care about, your stack), then systematically evaluates every project against it.

## Contract

| | |
|---|---|
| **Input** | A hackathon gallery URL (or list of projects) |
| **Output** | Tiered rankings with builder profiles and connection recommendations |
| **Cost** | ~$0.10-0.20 in API calls (GitHub free, Exa ~$0.01/search) |
| **Time** | 2-5 minutes depending on project count |

---

## How It Works

### Phase 1: Gather Projects

1. **Fetch the gallery URL** using `WebFetch` with the prompt: "Extract ALL project information. For each project: name, description, creator/team, category, tech stack, and links (demo, GitHub). Be exhaustive."
2. If the page is JS-rendered or returns incomplete data, fall back to `stableenrich.dev/api/firecrawl/scrape` via AgentCash.
3. Count the projects. If > 40, note that scoring will be batched.

### Phase 2: Build Your Rubric

This is the key differentiator — the rubric is built from YOUR context, not generic criteria.

1. **Read the user's context** to understand what they build and care about:
   - Check `~/.claude/CLAUDE.md` for project descriptions, stack, and active work
   - Check memory files in `~/.claude/projects/*/memory/` for ongoing initiatives
   - Check the current working directory for `package.json`, `README.md`, or similar
   - If context is thin, ask the user: "What are you working on? What tech stack? What problems interest you?"

2. **Generate 6 scoring dimensions** (1-5 scale each) tailored to the user's context. Each dimension gets a weight (1.0x, 1.25x, or 1.5x).

   Template — adapt the dimension NAMES and DESCRIPTIONS to match the user's actual work:

   | Dimension | Weight | What it measures |
   |-----------|--------|-----------------|
   | **[Core domain relevance]** | 1.5x | How closely does this relate to the user's primary domain? |
   | **[Stack/tooling fit]** | 1.5x | Could this integrate with or enhance the user's toolchain? |
   | **[Secondary domain]** | 1.25x | Relevance to the user's secondary interests |
   | **[Technical depth]** | 1.0x | Real engineering vs. wrapper/demo |
   | **[Composability]** | 1.0x | Could this plug into the user's existing projects? |
   | **[Novel insight]** | 1.0x | Introduces a pattern or idea the user hasn't seen |

   Example: For a frontend React developer, dimensions might be "UI/UX Innovation (1.5x)", "React Ecosystem Fit (1.5x)", "Design System Relevance (1.25x)", etc.

3. **Show the rubric to the user** before scoring. Ask: "Does this rubric capture what matters to you? Anything to adjust?"

### Phase 3: Score Projects (Parallel Subagents)

1. **Split projects into batches** of ~10 projects each.
2. **Launch parallel subagents** (one per batch) with this prompt template:

   ```
   You are evaluating hackathon projects for a developer who works on:
   [INSERT: user context summary — projects, stack, interests, active work]

   Score each project 1-5 on these dimensions, then compute weighted total:
   [INSERT: the 6 dimensions with weights from Phase 2]

   PROJECTS TO SCORE (Batch N):
   [INSERT: ~10 projects with names, descriptions, tech stack]

   For each project, provide:
   - Scores for all 6 dimensions
   - Weighted total
   - 1-2 sentence rationale focusing on WHY it's relevant (or not) to this user specifically

   Return results sorted by weighted total descending.
   ```

3. Wait for all subagents to complete.

### Phase 4: Enrich Builders

For the **top 15 projects** (by score), enrich the builders:

1. **GitHub profiles** (free via `gh api`):
   ```bash
   for user in [usernames]; do
     gh api "users/$user" --jq '{login, name, bio, company, blog, twitter: .twitter_username, location, followers, public_repos, created_at}'
   done
   ```

2. **Web search** for the top 5-8 builders using Exa via AgentCash ($0.01/query):
   ```
   POST https://stableenrich.dev/api/exa/search
   {"query": "[name] [username] [project keywords]", "numResults": 5, "contents": {"text": {"maxCharacters": 500}}}
   ```

3. Look for signals that differentiate "weekend hacker" from "serious builder":
   - GitHub account age and follower count
   - Company affiliation (e.g., works at a relevant org)
   - Prior art (have they shipped related projects before?)
   - Public talks, blog posts, or published packages
   - Twitter/social presence and engagement

### Phase 5: Compile & Present

1. **Merge scores** from all subagent batches into a single ranked list.

2. **Present in tiers**:

   **Tier 1: "Go look at these now" (top ~25%)**
   -- Table with: rank, project, score, builder name + handle, 1-line "why it matters to you"

   **Tier 2: "Worth a deeper look" (next ~25%)**
   -- Same table format

   **Tier 3: "Interesting but not urgent"**
   -- Condensed list

   **Tier 4: "Skip"**
   -- Just names

3. **Builder spotlight** for the top 5-6:
   - Name, location, company, Twitter/GitHub
   - What they've built before (prior art)
   - Why they're interesting to connect with specifically

4. **Key patterns**: Identify 2-3 themes across the top projects (e.g., "3 independent teams built spending governance -- this is a validated category")

5. **Connection recommendations**: "Reach out to X because Y" -- specific, actionable reasons tied to the user's work.

---

## Cost Breakdown

| Step | Tool | Cost |
|------|------|------|
| Fetch gallery | WebFetch | Free |
| Build rubric | Context reading | Free |
| Score batches | Subagents | Free (same session) |
| GitHub profiles | `gh api` | Free |
| Exa web search | AgentCash | ~$0.01/query x 5-8 = $0.05-0.08 |
| **Total** | | **~$0.05-0.10** |

---

## Edge Cases

- **JS-rendered gallery**: Use Firecrawl scrape ($0.013) as fallback
- **No CLAUDE.md / thin context**: Interview the user -- ask about their stack, interests, and current projects before building the rubric
- **Very large hackathon (100+ projects)**: Batch into groups of 10, use 10+ parallel subagents. Warn user it may take a few minutes.
- **No GitHub usernames visible**: Try to extract from project links, or search GitHub for the project name
- **AgentCash not available**: Skip Exa enrichment, rely on GitHub profiles only
