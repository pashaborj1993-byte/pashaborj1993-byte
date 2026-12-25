# Business systems, AI agents, and workflow automation

I build practical software for teams that want to sell faster, operate more cleanly, and spend less time on manual administration.

## What I build

- Custom web applications and customer portals
- Internal management systems for sales, projects, operations, finance, and support
- AI-assisted workflows for documents, knowledge, lead response, customer operations, and reporting
- Human-approved agent systems with clear permissions, audit trails, and recovery paths
- Integrations that connect the tools a business already uses

## Selected work

### AI infrastructure

- [llm-gateway](https://github.com/pashaborj1993-byte/llm-gateway): one OpenAI-compatible endpoint for OpenAI, Anthropic and local models, with automatic fallback, circuit breakers, and per-team rate limits and budgets in Redis. Load-tested at 1,000 requests a second on one CPU core.
- [grounded-rag](https://github.com/pashaborj1993-byte/grounded-rag): answers questions from company documents, checks every sentence against the lines it cites, and says "I don't know" when the documents don't cover it. Tested on 100 questions, with the results and the known blind spot in the README.
- [agent-orchestrator](https://github.com/pashaborj1993-byte/agent-orchestrator): a supervisor agent that plans, parallel worker agents with tools, and a pause for human review when a worker is unsure. LangGraph, Celery, Postgres and React.
- [agent-guard](https://github.com/pashaborj1993-byte/agent-guard): policy checks, approval gates and regression tests for AI agents and n8n workflows.
- [mcp-oauth-server-template](https://github.com/pashaborj1993-byte/mcp-oauth-server-template): a remote MCP server with OAuth 2.1, scopes, rate limiting and audit logging, in TypeScript.

### Products and automation

- [Sourcewise](https://github.com/pashaborj1993-byte/sourcewise): an internal knowledge assistant with exact citations and a human review queue ([live demo](https://pashaborj1993-byte.github.io/sourcewise/)).
- [Sunset for Jira](https://github.com/pashaborj1993-byte/sunset-for-jira): a governed lifecycle for temporary workarounds, with permissions, evidence checks, review tasks, and Rovo/MCP capabilities.
- [PayPilot](https://github.com/pashaborj1993-byte/paypilot): a team invoicing workflow with AI drafting, approval gates, authentication, and PayPal webhook verification.
- [n8n AI lead to CRM](https://github.com/pashaborj1993-byte/n8n-ai-lead-to-crm): qualifies inbound leads with Claude, asks a person to approve, then writes to HubSpot.
- [n8n German invoice extraction](https://github.com/pashaborj1993-byte/n8n-german-invoice-extraction): extracts German invoices with Claude and checks them against § 14 UStG before a person reviews them.
- [ClipKit](https://github.com/pashaborj1993-byte/ClipKit): turns long videos into captioned short clips on your own computer, with on-device speech to text.
- [Axiom](https://github.com/pashaborj1993-byte/axiom): a multilingual learning product with onboarding, accounts, progress tracking, and mobile shells.

## How I work

I start with the workflow and the commercial or operational result—not a preferred framework. The first release should be small, measurable, secure enough for its data, and maintainable by the team that owns it.

For consequential actions—customer commitments, payments, access changes, or external system writes—I design visible human approval and an auditable recovery path.

## Typical engagements

1. Workflow audit — find the manual process costing the most time, money, or customer trust.
2. Fixed-scope build — deliver the smallest working application, integration, or agent workflow.
3. Pilot and expansion — prove the result with a real team before scaling features or automation.

## Current focus

Business operations systems, customer-facing applications, practical AI agents, and workflow automation for service businesses and operations-heavy teams.

## Contact

[LinkedIn — Pasha Borjkhani](https://www.linkedin.com/in/pasha-borjkhani-28738086/)
