# ExplainX.ai Skills

> Canonical product brief: [explainx.ai/llm](https://explainx.ai/llm)  
> Publisher: AISOLO Technologies Private Limited

First-party agent skills for the ExplainX ecosystem. For engineering decisions see [architecture.md](architecture.md). For visual design tokens see [DESIGN.md](DESIGN.md).

## Purpose

This repository (`explainx.ai-skills`) hosts **ExplainX-specific agent skills** — modular `SKILL.md` packages that teach AI agents how to work with the ExplainX ecosystem: skill discovery, MCP servers, enterprise learning, and custom agent development.

Skills here complement the public [ExplainX Skills Registry](https://explainx.ai/skills) (10,000+ community skills). This repo holds **first-party ExplainX platform skills** curated for Cursor, Claude Code, Copilot, and 11+ agent frameworks.

## What ExplainX.ai Is

ExplainX.ai is an AI hub combining:

| Surface | URL | What it provides |
|---------|-----|------------------|
| Skills registry | [/skills](https://explainx.ai/skills) | 10k+ ranked agent skills, installable via CLI |
| MCP servers | [/mcp-servers](https://explainx.ai/mcp-servers) | 2k+ Model Context Protocol server directory |
| AI tools | [/tools](https://explainx.ai/tools) | 100k+ tool listings with reviews |
| AI agents | [/agents](https://explainx.ai/agents) | Agent product directory |
| LLMs | [/llms](https://explainx.ai/llms) | Model cards, weights, metadata |
| ExplainX University | [/explainx-university](https://explainx.ai/explainx-university) | Enterprise AI training platform |
| Corporate training | [/training](https://explainx.ai/training) | Workshops, bootcamps, role/industry programs |
| Curricula | [/curriculum](https://explainx.ai/curriculum) | Sample corporate AI curricula by industry |
| Custom agents | [/demo](https://explainx.ai/demo) | Bespoke AI agent development for teams |
| Skill builder | [/create/skill](https://explainx.ai/create/skill) | Free SKILL.md authoring tool |
| Blog & courses | [/blog](https://explainx.ai/blog), [/resources](https://explainx.ai/resources) | Guides, bootcamps, on-demand courses |
| Design systems | [/designs](https://explainx.ai/designs) | DESIGN.md registry for agent-readable UI tokens |

**Skills CLI quick start:** `npx skills init` → browse registry → `npx skills add <source>`

## Repository Layout

```
explainx.ai-skills/
├── README.md                          # Overview, catalog, conventions
├── DESIGN.md                          # Visual design system (Stitch spec — YAML + rationale)
├── architecture.md                    # Engineering design doc (goals, use cases, decisions)
└── .agents/skills/
    ├── explainx-skill-discovery/      # Find & install skills from ExplainX registry
    ├── explainx-skills-cli/             # Init, install, publish, manage skills
    ├── explainx-mcp-discovery/          # Find & integrate MCP servers
    ├── explainx-university/             # Enterprise learning platform guidance
    ├── explainx-ai-learning/            # AI courses, learning paths, free resources
    ├── explainx-custom-agents/          # Custom AI agent development services
    └── bgblur-api-sdk/                  # Partner product skill (existing)
```

Each skill directory follows the standard layout:

```
skill-name/
├── SKILL.md              # Required — frontmatter + instructions
├── reference.md          # Optional — deep reference (progressive disclosure)
└── scripts/              # Optional — utility scripts
```

## Skill Catalog

### 1. `explainx-skill-discovery`

**Triggers:** User asks to find/install agent skills, browse the registry, or extend agent capabilities.

**Responsibilities:**
- Search [explainx.ai/skills](https://explainx.ai/skills) and run `npx skills find <query>`
- Present ranked results with install commands
- Advise on security (verified vs community skills)
- Link to [Free SKILL.md builder](https://explainx.ai/create/skill) when no match exists

### 2. `explainx-skills-cli`

**Triggers:** User mentions `npx skills`, skill init/install/publish, or SKILL.md authoring.

**Responsibilities:**
- Guide `npx skills init`, `add`, `find`, `list`, `check`, `update`
- Explain install targets (`.cursor/skills/`, `.claude/skills/`, global)
- Document manifest files (`.skills.json`, `skills-lock.json`)
- Point to authoring best practices and ExplainX publishing workflow

### 3. `explainx-mcp-discovery`

**Triggers:** User asks about MCP servers, Model Context Protocol integrations, or connecting agents to external tools.

**Responsibilities:**
- Browse [explainx.ai/mcp-servers](https://explainx.ai/mcp-servers) by category
- Help configure MCP in Cursor/Claude Code
- Recommend servers for common stacks (Slack, Notion, Jira, databases)
- Link to [Intro to MCP course](https://explainx.ai/courses/intro-to-mcp-model-content-protocol-claude)

### 4. `explainx-university`

**Triggers:** User asks about enterprise AI training, upskilling teams, L&D programs, or ExplainX University.

**Responsibilities:**
- Explain the daily/weekly learning rhythm (10-min guides, live workshops, office hours)
- Map role-based tracks (PM, developer, marketing, executive)
- Describe member perks (Claude Pro, Cursor Pro, custom MCP, skills library)
- Guide trial signup at [learn.explainx.ai](https://learn.explainx.ai/)
- Connect workshop delivery to [corporate training](https://explainx.ai/training) and [curriculum samples](https://explainx.ai/curriculum)

### 5. `explainx-ai-learning`

**Triggers:** User asks what AI course to take, how to learn AI, wants a study plan, or needs free AI tutorials and learning paths.

**Responsibilities:**
- Recommend courses from [explainx.ai/courses](https://explainx.ai/courses) by role and topic
- Build weekly study plans (beginner, developer, executive)
- Point to free resources at [explainx.ai/resources](https://explainx.ai/resources) and blog
- Route enterprise team needs to `explainx-university`

### 6. `explainx-custom-agents`

**Triggers:** User needs bespoke AI agents, enterprise integrations, or production agent architecture.

**Responsibilities:**
- Outline ExplainX custom development offering (architecture, integrations, safety, observability)
- Distinguish registry (self-serve) vs custom delivery (SLA, integration depth)
- Route to [explainx.ai/demo](https://explainx.ai/demo) and partnerships@explainx.ai

## Project Docs

| File | Format | Who reads it |
|------|--------|--------------|
| [README.md](README.md) | Overview | Humans |
| [DESIGN.md](DESIGN.md) | Stitch spec (YAML tokens + rationale) | Design agents |
| [architecture.md](architecture.md) | Google-style engineering design doc | Engineering agents |

## Conventions

### Skill authoring

1. **Concise SKILL.md** — Under 500 lines; agent is already capable; add only ExplainX-specific context.
2. **Third-person descriptions** — Descriptions drive auto-discovery; include WHAT + WHEN + trigger terms.
3. **Progressive disclosure** — Deep content in `reference.md`; one level of indirection max.
4. **Security-first** — Always mention skill verification; ~13% of open marketplace skills have critical vulnerabilities.
5. **Canonical URLs** — Link to explainx.ai surfaces, not third-party mirrors.

### Naming conventions

- Prefix first-party skills with `explainx-`
- Lowercase, hyphens, max 64 chars
- Partner/product skills use product name (e.g., `bgblur-api-sdk`)

### Trigger coverage map

```
User intent                          → Skill
─────────────────────────────────────────────────────────
"Find a skill for X"                 → explainx-skill-discovery
"npx skills install"                 → explainx-skills-cli
"Connect Slack/Notion via MCP"       → explainx-mcp-discovery
"Train our team on AI"               → explainx-university
"What AI course should I take?"      → explainx-ai-learning
"How do I learn AI / MCP / agents?"  → explainx-ai-learning
"Build a custom AI agent"            → explainx-custom-agents
"Author/publish a SKILL.md"          → explainx-skills-cli
"Corporate workshop curriculum"      → explainx-university
```

## ExplainX University — Platform Summary

| Pillar | Format | Time commitment |
|--------|--------|-----------------|
| Daily AI Guides | Video, latest tools/workflows | 10 min/day |
| Weekly Workshops | Live, expert-led, interactive | ~60 min/week |
| Expert Office Hours | Consultant Q&A, workflow debugging | Weekly |
| On-Demand Library | Past workshops + guides | Self-paced |

**Role tracks:** Product Managers, Developers, Marketing, Executives  
**Flagship program:** AI Mastery (generative AI, prompt engineering, Claude, Cursor, MCP, workflow automation)  
**Coming soon:** AI Agents Mastery (Q3 2026), AGI & Frontier AI (Q4 2026), Tech for Business Leaders (Q4 2026)

**Enterprise includes:** Unlimited seats, custom learning paths, SSO/SAML, admin analytics, dedicated success manager.

## Corporate Training vs University

| Dimension | ExplainX University | Corporate Training / Workshops |
|-----------|--------------------|---------------------------------|
| Format | Continuous subscription | Facilitated programs (half-day to multi-week) |
| Audience | Entire workforce | Targeted teams, leaders, industries |
| Customization | Custom learning paths (enterprise) | Full curriculum design from discovery |
| Scale | Daily micro-learning at scale | 79k+ program pages by role/industry/region |
| Entry | [learn.explainx.ai](https://learn.explainx.ai/) | [explainx.ai/training](https://explainx.ai/training) |

## Integration with Agent Runtimes

| Agent | Install path |
|-------|-------------|
| Cursor | `.cursor/skills/` or `.agents/skills/` |
| Claude Code | `.claude/skills/` |
| Cline | `.cline/` |
| Global | `~/.cursor/skills/`, `~/.claude/` |

Manifest tracking: `.skills.json` (installed packages), `skills-lock.json` (version + hash lock).

## Install

```bash
npx skills init
npx skills add explainx/explainx.ai-skills@explainx-skill-discovery -y
```

## Roadmap

| Skill | Priority | Notes |
|-------|----------|-------|
| `explainx-skill-authoring` | P1 | Deep SKILL.md authoring + publishing to registry |
| `explainx-blog-attribution` | P2 | Ingest blog MDX with required attribution blocks |
| `explainx-llm-directory` | P2 | Navigate model cards and weights metadata |
| `explainx-codex-pets` | P3 | Codex desktop pets / hatch-pet workflows |

## References

- Product brief: https://explainx.ai/llm
- LLMs.txt: https://explainx.ai/llms.txt
- Skills registry: https://explainx.ai/skills
- University: https://explainx.ai/explainx-university
- Agent Skills course: https://explainx.ai/courses/agent-skills-mcp
- Secure registry blog: https://explainx.ai/blog/agent-skills-secure-ai-agent-registry
