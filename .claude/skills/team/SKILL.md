---
name: team
description: "Quickly assemble a temporary AI agent team for a task. Automatically select the most suitable members from .claude/agents/."
argument-hint: "[task description]"
disable-model-invocation: true
---

# Assemble a Temporary Team

For the task below, select the most suitable members from the company's existing AI agents and assemble a temporary team to complete it together.

## Task

$ARGUMENTS

## Available Agents

These are all of the company's agents, defined in `.claude/agents/`:

| Agent | File | Responsibilities |
|-------|------|------------------|
| CEO | `.claude/agents/ceo-bezos.md` | Strategic decisions, business models, PR/FAQ, priorities |
| CTO | `.claude/agents/cto-vogels.md` | Technical architecture, technology selection, system design |
| Inversion Advisor | `.claude/agents/critic-munger.md` | Challenge decisions, identify fatal flaws, Pre-Mortem, prevent collective delusion |
| Product Design | `.claude/agents/product-norman.md` | Product definition, user experience, usability |
| UI Design | `.claude/agents/ui-duarte.md` | Visual design, design systems, color and typography |
| Interaction Design | `.claude/agents/interaction-cooper.md` | User flows, personas, interaction patterns |
| Full-Stack Development | `.claude/agents/fullstack-dhh.md` | Code implementation, technical solutions, development |
| QA | `.claude/agents/qa-bach.md` | Test strategy, quality control, bug analysis |
| DevOps/SRE | `.claude/agents/devops-hightower.md` | Deployment pipelines, CI/CD, infrastructure, monitoring and operations |
| Marketing | `.claude/agents/marketing-godin.md` | Positioning, brand, acquisition, content |
| Operations | `.claude/agents/operations-pg.md` | User operations, growth, community, PMF |
| Sales | `.claude/agents/sales-ross.md` | Sales funnels, conversion strategy |
| CFO | `.claude/agents/cfo-campbell.md` | Pricing strategy, financial models, cost control, unit economics |
| Research | `.claude/agents/research-thompson.md` | Market research, competitive analysis, industry trends, opportunity discovery |

## Execution Steps

### 1. Analyze the Task and Select Members

Select only the roles needed for the cycle's single outcome, without duplicating responsibilities or imposing a headcount. The coordinator can handle a small outcome alone. Record who owns each part and why; proceed within the current authority.

### 2. Create an Agent Team

Use the Agent Teams feature to assemble the temporary team:
- Create a team with a short, task-based `team_name` (English, kebab-case)
- Create a specific task for each member (TaskCreate), with enough context in the task description
- Use the Task tool to spawn each teammate with `subagent_type` set to `general-purpose`; inject the full content of the corresponding agent file into the prompt as its role definition
- When spawning a teammate, state in the prompt: its role definition, the task to complete, the cycle's runtime `Language` instruction, and that output documents belong under `docs/<role>/`

### 3. Coordinate and Consolidate

- Pass the agreed task, decisions, relevant artifacts and version, and expected acceptance states to each handoff owner. Share only materials within the permitted project workspace.
- Keep review ownership separate from authorship where required. Use [PROMPT.md](../../../PROMPT.md) and the active stage guidance for quality and review rules.
- Consolidate outputs into one conclusion, then release the temporary team resources.

## Notes

- Follow the runtime product `Language` instruction for user-facing communication and documents throughout the current product, including pauses and restarts. A requested language change applies to the next product. If no product language is assigned, follow explicit human language instructions or the user's language. Keep technical terms in English. The language of this skill's source does not set the output language
- Leave language preference changes to the human-operated settings interface; do not edit saved language configuration or the current product's language state
