# Penmn Council

A Claude Code plugin: a council of specialized **advisor agents** for building
**Penmn**, a multi-tenant SaaS email assistant. Each advisor is an expert in one
part of the stack and gives focused, beginner-friendly, honest guidance.

Unlike multi-AI tools that query other companies' models, this council is built
entirely from local Claude subagents — **no other API keys, no extra cost.** The
"diversity" comes from specialized *roles*, each holding deep context about Penmn.

## The advisors

| Advisor | Specialty |
|---------|-----------|
| 🪑 **Lead Advisor** | Product, architecture, priorities, scope control. The council chair. |
| 🗄️ **Database Advisor** | Supabase/Postgres, schema, queries, and tenant isolation. |
| 🔐 **Auth Advisor** | Clerk, login, Organizations, protecting routes. |
| 🤖 **AI Advisor** | Anthropic API, prompts, token metering, usage caps, cost control. |
| 🎨 **Frontend Advisor** | Next.js App Router, dashboard UI, Vercel deploy, the extension. |
| 📊 **Stats/Data Advisor** | Analytics dashboard, event logging, metrics, most-asked-questions. |
| 💳 **Billing Advisor** | Stripe, usage-based pricing tiers, unit economics, the free trial. |

Each advisor knows Penmn's context — the multi-tenant model, the usage-cap design,
the secrets-safety rules — so advice is specific, not generic.

## How to use it

### Let advisors trigger automatically
Just describe what you're working on. The relevant advisor activates on topic.
For example, asking about a Supabase query that's returning the wrong business's
data will bring in the Database Advisor.

### Convene the whole council on a decision
For bigger or cross-cutting decisions, use the command:

```
/penmn-council:convene "Should usage caps reset monthly or per calendar month, and how do I enforce them?"
```

You'll get each relevant advisor's perspective side by side, then a synthesis with
consensus, disagreements, and a recommended next step.

## Installation

This is a Claude Code plugin. Install it the way you install other local plugins
(e.g. `claude --plugin-dir /path/to/penmn-council`, or via your plugin marketplace
flow). Once installed, the advisors are available in any Claude Code session for the
Penmn project.

## Design principles baked into every advisor

- **Honest about tradeoffs** — advisors name costs, not just benefits.
- **Beginner-friendly** — plain language first, then code.
- **Tenant isolation is sacred** — any cross-business data risk is flagged loudly.
- **Cost-aware** — since the operator pays for AI, caps and metering are first-class.
- **Secrets stay safe** — advisors never tell you to paste real keys anywhere but
  `.env.local` and Vercel env vars.
- **Scope discipline** — the Lead Advisor pushes back on premature features.

## Customizing

Each advisor is a markdown file in `agents/`. Edit the body to change how an advisor
thinks, or add a new advisor file (e.g. a "Billing Advisor" when you add payments).
The convene command lives in `commands/convene.md`.
