# Agent workflows

A collection of **12 specialist roles and two skills** for AI-assisted product development, marketing and research. I wrote these instructions to make decisions visible as work moves from one person or agent to another.

A role defines what information to collect, which decisions it owns and what it hands off. A skill describes a single repeatable task. Both are Markdown files that you can read, adapt and use in your own agent environment.

## Example — turn a request into a product brief

Suppose a customer asks to download their order history. “Add an export button” sounds specific, but it leaves open who can export data, what the file contains and how to handle an empty account.

Clone or download the collection, give your assistant read access to it and try this prompt in a project.

```text
Read project-rules.md and agents/business-analyst.md from agent-workflows.

A customer wants to download their order history as a CSV file.
Review the existing account and order documentation.
Ask about decisions that would change the scope.
Once I confirm those decisions, draft docs/prd-order-export.md
and a handoff for the engineer. Leave application code unchanged.
```

The [PRD template](resources/business-analyst/references/prd-template-v2.md) gives each requirement an ID. The [handoff](resources/business-analyst/handoff-template.md) carries confirmed decisions, exclusions and open questions forward. For example, if the customer can export only their own orders, the reviewer can trace that requirement to an authorization check and QA can test it with two accounts.

## Choose a role

| Role | Output |
| --- | --- |
| [Business analyst](agents/business-analyst.md) | A scoped product brief with confirmed requirements and open questions |
| [System architect](agents/system-architect.md) | API contracts, data models, migration decisions and implementation boundaries |
| [Project manager](agents/pm-agent.md) | Ordered tasks, dependencies and decisions requiring human input |
| [Design agent](agents/design-agent.md) | User flows, interface states, design tokens and accessibility requirements |
| [Code reviewer](agents/code-reviewer.md) | Prioritized findings tied to the implementation and its requirements |
| [QA agent](agents/qa-agent.md) | Checks, reproduction steps, evidence and a release recommendation |
| [Knowledge agent](agents/knowledge-agent.md) | Documentation, onboarding guides and release notes |
| [Marketing analyst](agents/marketing-analyst.md) | A marketing brief and a list of missing inputs for each deliverable |
| [Product marketing agent](agents/product-marketing-agent.md) | Positioning, pricing, launch plans, lifecycle messaging or creative briefs |
| [Quant analyst](agents/quant-analyst.md) | Research hypotheses, reproducible backtests and limits on what the results show |
| [Risk manager](agents/risk-manager.md) | Exposure analysis, stress tests and risk limits |
| [Agent creator](agents/agent-creator.md) | Role definitions, instruction reviews and handoff rules |

## Two standalone skills

- **[Audit bloat](skills/audit-bloat/SKILL.md)** identifies unused code and avoidable complexity. Ask for a ranked report with evidence before approving changes.
- **[Build a startup pitch deck](skills/build-startup-pitch-deck/SKILL.md)** connects claims on slides to sources and an editable financial workbook. It requires tools that can create and render presentations and spreadsheets.

## Adapting the workflows

For product changes, start with the smallest role that can resolve the open question. Use the [implementation checklist](resources/system-architect/references/implementation-handoff-checklist.md) when technical decisions span components. For review and QA, point to the actual change and the requirements it should satisfy.

For marketing work, select the requested deliverables in the [scope matrix](resources/marketing-analyst/DELIVERABLE_SCOPE_MATRIX_TEMPLATE.md), fill in the [brief](resources/marketing-analyst/MARKETING_BRIEF_TEMPLATE.md) and use the [question library](resources/marketing-analyst/MARKETING_BRIEF_QUESTION_LIBRARY.md) to resolve gaps. A missing media budget can hold up a paid campaign while positioning work continues.

Keep the directory layout intact. Paths beginning with `agents/`, `resources/` and `skills/` refer to this collection. Project documents and task files belong in the project you are working on. Configure tools, model access and permissions in your runtime. The quantitative roles cover research and risk review only.

[Project rules](project-rules.md) · [License](LICENSE) · [Credits](NOTICE.md)
