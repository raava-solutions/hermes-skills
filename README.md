# Hermes Skills Registry

Shared skill definitions for Raava fleet agents managed by [Hermes](https://github.com/raava-solutions/fleet-api). Skills are Markdown files that inject domain-specific instructions into an agent's system prompt at deployment time.

## How It Works

Each skill is a `SKILL.md` file inside a category folder. When Hermes provisions an agent, it reads the agent's assigned skills from the fleet API, fetches the corresponding `SKILL.md` files from this registry, and appends them to the agent's system prompt alongside its `SOUL.md`.

```
common/raava-fleet-ops/SKILL.md   — every agent gets this
sales/lead-qualification/SKILL.md — sales agents get this
support/ticket-triage/SKILL.md    — support agents get this
```

## Skill Categories

| Category | Purpose |
|---|---|
| `common/` | Skills installed on every agent regardless of role |
| `sales/` | Lead qualification, outreach, CRM workflows |
| `support/` | Ticket triage, customer communication, escalation |
| `research/` | Market analysis, competitor intel, report generation |
| `operations/` | System monitoring, log analysis, remediation |

## Installing Skills on an Agent

Skills are assigned to agents via the Fleet API:

```bash
curl -X PATCH https://api.raava.io/v1/agents/{agent_id} \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"skills": ["common/raava-fleet-ops", "sales/lead-qualification"]}'
```

Or through the Paperclip dashboard under Agent Configuration > Skills.

## Registry Manifest

`manifest.yaml` is the source of truth for available skills. Hermes reads this file to validate skill references and resolve paths.

## Contributing a New Skill

1. Create a new folder under the appropriate category: `category/skill-name/`
2. Write a `SKILL.md` file with YAML frontmatter (see existing skills for the format)
3. Add the skill to `manifest.yaml`
4. Open a PR with a description of what the skill does and which agent roles should use it

### SKILL.md Format

```markdown
---
name: skill-name
version: "1.0.0"
category: category
description: One-line description
author: your-name
---

# Skill Title

Instructions the agent should follow when this skill is active.
```

### Guidelines

- Keep skills focused — one skill, one capability
- Write instructions as if briefing a new team member
- Include concrete examples of good and bad behavior
- Specify escalation paths when the skill reaches its limits
- Version bump when changing behavior (semver)
