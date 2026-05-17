# Agent Marketplace

This repository contains the methodology, specifications, and playbooks for the **Agent Link** platform — a network of specialized AI assistants for home service contractors.

## What is Agent Link?

Agent Link is a productized multi-agent system that handles the ongoing digital marketing and SEO maintenance for home service businesses (painters, roofers, etc.). The "editor-in-chief" model means the contractor approves, the agents do the work — approximately 20–30 minutes of effort in week one, and ~2 minutes per week ongoing.

## Repository Structure

```
Agent-Marketplace/
├── agents/                    # Individual agent specifications
│   └── local-seo/             # Local SEO / GEO agent
│       ├── Local-SEO-Launch-Playbook.md
│       └── Local-SEO-Agent-Specification.md
└── README.md
```

## Agents

### Local SEO Agent (v1.1)

The first productized agent in the marketplace. Handles:

- **Gap Auditor** — Identifies missing schema, thin content, and citation gaps
- **Editorial Agent** — Injects in-paragraph internal links and topical FAQ content
- **Publisher Agent** — Commits and deploys approved content changes
- **Schema Auditor** — Validates and repairs JSON-LD structured data
- **GEO Agent** — Monitors AI search engines for brand hallucinations and submits corrections

**Reference implementation:** [Beams & Dreams Painting LLC](https://beamsanddreamsllc.com) — Little Rock, AR

## Build Target

The agent framework is being built on [Lovable](https://lovable.dev) with Claude handling the agent orchestration layer. See `Local-SEO-Agent-Specification.md` for the full architecture, state machine, sub-agent prompts, and build timeline.

## Multi-Tenant Architecture Note

All agent data must be completely siloed per contractor. The coordination layer schema must enforce tenant isolation so that Contractor A's data is never accessible to Contractor B's agents. This is the #1 architectural requirement for the marketplace product.

---

*Private repository — methodology and IP of Agent Link platform.*
