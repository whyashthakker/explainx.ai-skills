# Design Doc: ExplainX First-Party Agent Skills Repository

| Field | Value |
|-------|-------|
| **Status** | Approved |
| **Authors** | ExplainX Platform Team |
| **Created** | 2026-05-21 |
| **Last updated** | 2026-05-21 |
| **Reviewers** | — |

---

## Context

ExplainX.ai operates a large AI hub: 10,000+ agent skills, 2,000+ MCP servers, 100,000+ tools, plus [ExplainX University](https://explainx.ai/explainx-university) for enterprise training and custom agent development services.

Users interact with ExplainX through multiple surfaces (registry, CLI, university, corporate training, demo). General-purpose AI agents lack ExplainX-specific context — they do not know how to search the registry safely, configure MCP from the directory, recommend University vs workshops, or route custom-agent inquiries.

Community skills in the open registry cover generic tasks (React, testing, PDFs) but do not encode ExplainX platform knowledge. Enterprise customers and developers need **first-party skills** that agents can auto-invoke when users ask ExplainX-related questions.

**Related docs:**
- Product brief: https://explainx.ai/llm
- Skills registry: https://explainx.ai/skills
- Repository README: [README.md](README.md)
- Visual design system: [DESIGN.md](DESIGN.md)

---

## Goals

- Provide installable first-party skills that teach agents ExplainX platform workflows.
- Cover the six highest-frequency user intents: skill discovery, CLI usage, MCP discovery, enterprise learning, AI learning paths, custom agents.
- Follow standard `SKILL.md` conventions so skills work in Cursor, Claude Code, Copilot, and 11+ frameworks via `npx skills`.
- Keep each skill under 500 lines with progressive disclosure (`reference.md` for depth).
- Establish naming, security, and authoring conventions for future ExplainX skills in this repo.

## Non-Goals

- Replacing or mirroring the full 10k+ community skills registry in this repo.
- Building a runtime, CLI, or registry backend — we consume existing `npx skills` infrastructure.
- Embedding proprietary enterprise pricing or contract terms in skill files.
- Auto-generating skills from explainx.ai web pages (manual curation only for v1).
- Supporting non-agent consumers (mobile apps, static docs) — skills target AI coding agents only.

---

## Use Cases

### UC-1: Developer finds a skill for a task

**Actor:** Developer using Cursor  
**Flow:** User asks "find a skill for PR reviews" → agent searches ExplainX registry via `npx skills find`, presents ranked results with install commands, flags security considerations.  
**Acceptance:** Agent returns install command + explainx.ai link without hallucinating skill names.

### UC-2: Team lead evaluates enterprise AI training

**Actor:** L&D or engineering leader  
**Flow:** User asks "how do we upskill 200 developers on AI?" → agent explains ExplainX University rhythm, role tracks, trial path, and when to use corporate workshops instead.  
**Acceptance:** Agent distinguishes University (continuous) vs Training (facilitated) and links to learn.explainx.ai.

### UC-3: Developer configures MCP integration

**Actor:** Developer setting up Cursor  
**Flow:** User asks "connect Slack via MCP" → agent browses explainx.ai/mcp-servers, recommends server, provides config template with env-var auth pattern.  
**Acceptance:** Agent does not hardcode secrets; references directory URL.

### UC-4: Enterprise scopes custom agent project

**Actor:** Product or platform team  
**Flow:** User describes production agent need with CRM integration → agent distinguishes self-serve (registry/MCP) vs custom delivery, provides scoping template, routes to partnerships@explainx.ai.  
**Acceptance:** Agent recommends self-serve when sufficient; does not oversell custom development.

### UC-5: Author publishes a new ExplainX skill

**Actor:** ExplainX contributor  
**Flow:** Contributor adds skill under `.agents/skills/explainx-*` following conventions in README → skill installable via `npx skills add`.  
**Acceptance:** SKILL.md has valid frontmatter, third-person description with triggers, body < 500 lines.

### UC-6: Individual asks what AI course to take

**Actor:** Developer, PM, or executive learning independently  
**Flow:** User asks "how do I learn AI agents?" → agent assesses role/level, recommends explainx.ai/courses, builds weekly study plan, links free resources.  
**Acceptance:** Agent provides ordered learning path; routes team-wide needs to explainx-university.

---

## Proposed Design

### Overview

Create `explainx.ai-skills` — a versioned Git repository of first-party skills under `.agents/skills/`, installable individually or as a bundle via the Skills CLI.

```
explainx.ai-skills/
├── README.md                 # Catalog, conventions, quick reference
├── DESIGN.md                 # Visual design system (Stitch spec)
├── architecture.md           # This document
└── .agents/skills/
    ├── explainx-skill-discovery/
    ├── explainx-skills-cli/
    ├── explainx-mcp-discovery/
    ├── explainx-university/
    ├── explainx-ai-learning/
    ├── explainx-custom-agents/
    └── [partner-skills]/     # e.g. bgblur-api-sdk
```

### Skill boundaries

| Skill | Owns | Delegates to |
|-------|------|--------------|
| `explainx-skill-discovery` | Registry search, install, security guidance | `explainx-skills-cli` for init/publish |
| `explainx-skills-cli` | CLI commands, SKILL.md structure, manifests | `explainx-skill-discovery` for search |
| `explainx-mcp-discovery` | MCP directory, Cursor/Claude config patterns | `explainx-university` for enterprise MCP |
| `explainx-university` | Learning rhythm, role tracks, trial/enterprise | `reference.md` for curriculum patterns |
| `explainx-ai-learning` | Course catalog, study plans, free resources | `explainx-university` for team subscriptions |
| `explainx-custom-agents` | Scoping, architecture, rollout phases | Other skills for self-serve paths |

### SKILL.md contract

Every skill MUST include:

```yaml
---
name: explainx-<domain>        # lowercase, hyphens, max 64 chars
description: >                 # third person, WHAT + WHEN, trigger terms
  ...
---
```

Optional frontmatter (used where helpful): `argument-hint`, `allowed-tools`.

Content rules:
- Main file ≤ 500 lines
- Deep reference in sibling `reference.md` (one level deep only)
- Canonical explainx.ai URLs, not third-party mirrors
- Security callouts for skill/MCP install flows

### Trigger routing

Agents select skills by description match. Each description embeds explicit trigger phrases (e.g., "ExplainX University", "npx skills", "MCP server") to reduce ambiguity with generic `find-skills` personal skills.

### Distribution

```bash
npx skills init
npx skills add explainx/explainx.ai-skills@explainx-skill-discovery -y
```

Skills listed on explainx.ai/skills registry once repo is public. Enterprise University members receive library access as a platform perk (documented in `explainx-university`, not enforced in repo).

---

## Alternatives Considered

### A. Single monolithic `explainx-platform` skill

**Pros:** One install, simpler discovery.  
**Cons:** Large context footprint; poor trigger precision; violates progressive disclosure.  
**Decision:** Rejected — split by user intent domain.

### B. Embed platform knowledge in explainx.ai/docs only (no skills)

**Pros:** No repo maintenance; docs always current if synced.  
**Cons:** Agents do not auto-load docs; users must paste links; no CLI-integrated workflows.  
**Decision:** Rejected — skills enable ambient agent capability.

### C. Generate skills automatically from site CMS

**Pros:** Always up to date.  
**Cons:** Noisy triggers, token bloat, hard to review for prompt injection; v1 complexity.  
**Decision:** Deferred — manual curation for v1; revisit if drift becomes painful.

### D. Host skills only in global registry, no dedicated repo

**Pros:** Single distribution surface.  
**Cons:** No version control for ExplainX-owned skills; harder for enterprise customers to audit/fork.  
**Decision:** Rejected — dedicated repo for first-party skills with git history and review.

---

## Cross-Cutting Concerns

### Security

- Skill-discovery and MCP-discovery skills MUST warn users to review untrusted packages (~13% of open marketplace skills have critical vulnerabilities per ExplainX research).
- Never instruct agents to hardcode API keys; use env vars.
- Partner skills (e.g., `bgblur-api-sdk`) isolated by naming convention, not prefixed `explainx-`.

### Privacy

- Skills do not collect user data or phone home.
- Enterprise training flows reference public URLs only; no customer data in skill content.

### Observability

- No runtime telemetry in v1.
- Success measured by registry install counts and support ticket reduction (see Metrics).

### Maintainability

- README holds catalog and conventions; architecture.md holds engineering decisions; DESIGN.md holds visual tokens.
- When platform URLs or offerings change, update affected SKILL.md files in the same PR.
- `reference.md` for content that changes frequently (curriculum lists) to keep SKILL.md stable.

---

## Implementation Plan

| Phase | Scope | Deliverable |
|-------|-------|-------------|
| **P0** | Core six skills + README | explainx-skill-discovery, explainx-skills-cli, explainx-mcp-discovery, explainx-university, explainx-ai-learning, explainx-custom-agents |
| **P1** | Registry listing | Publish repo to explainx.ai/skills with install commands |
| **P1** | `explainx-skill-authoring` | Deep authoring + publish workflow skill |
| **P2** | `explainx-llm-directory`, `explainx-blog-attribution` | Additional surfaces |
| **P3** | Auto-sync tooling (if drift observed) | Evaluate CMS → SKILL.md pipeline |

**P0 status:** Complete.

---

## Metrics & Success Criteria

| Metric | Target | Measurement |
|--------|--------|-------------|
| Skill install count (registry) | Top 100 within 90 days | explainx.ai/skills analytics |
| Agent answer accuracy | Users report correct ExplainX URLs/commands | Support feedback, spot checks |
| Skill file size | All SKILL.md < 500 lines | CI lint (future) |
| Security incidents | Zero from first-party skills | Security review on each PR |
| Enterprise adoption | Bundled in University onboarding docs | L&D team tracking |

---

## Open Questions

1. Should we add CI to validate SKILL.md frontmatter and line counts on every PR?
2. Do enterprise customers need a private fork workflow documented in `explainx-university`?
3. When should `explainx-skill-authoring` merge with vs replace generic create-skill guidance?
4. Should partner skills (bgblur) live in this repo or a separate `explainx-partner-skills` repo?

---

## Conclusion

**Decision:** Ship `explainx.ai-skills` as a dedicated first-party repository with six domain-scoped skills, standard SKILL.md layout under `.agents/skills/`, README for catalog/conventions, and this architecture doc for engineering decisions.

**Rationale:** Domain-scoped skills optimize trigger accuracy and context size. A git-backed repo gives enterprise customers auditability and version control. Manual curation balances quality and security against the complexity of auto-generation.

**Next steps:** List skills on explainx.ai/skills registry; add CI validation; implement P1 `explainx-skill-authoring` skill.
