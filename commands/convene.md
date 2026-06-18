---
description: Convene Penmn's council of advisors on a decision and get each perspective plus a synthesis.
argument-hint: "<your question>"
---

# Convene the Penmn Council

The user wants the council's combined perspective on a Penmn decision.

Their question: **$ARGUMENTS**

Convene the relevant advisors and produce a side-by-side set of perspectives followed by a
synthesis. Follow these steps:

1. **Decide who's relevant.** Based on the question, choose which advisors to consult from:
   - `penmn-lead-advisor` (product/architecture/priorities) — almost always include
   - `penmn-database-advisor` (Supabase/schema/tenant data)
   - `penmn-auth-advisor` (Clerk/login/orgs/route protection)
   - `penmn-ai-advisor` (Anthropic API/prompts/cost/caps)
   - `penmn-frontend-advisor` (Next.js/dashboard/deploy/extension)
   - `penmn-stats-advisor` (analytics/dashboard metrics/event logging)
   - `penmn-billing-advisor` (Stripe/pricing/usage tiers/unit economics)

   Skip advisors that clearly don't apply. For a focused question, 2-3 advisors is plenty;
   for a broad architectural one, convene more.

2. **Consult each chosen advisor** using the Task tool, one subagent per advisor, asking each
   the user's question framed for their specialty. Gather their responses.

3. **Present the perspectives side by side**, each under a clear labeled heading, e.g.:

   ```
   ## 🪑 Lead Advisor
   ...their take...

   ## 🗄️ Database Advisor
   ...their take...

   ## 🔐 Auth Advisor
   ...their take...
   ```

4. **Write a synthesis** at the end titled `## Synthesis` that:
   - states where the advisors agree (consensus),
   - surfaces any genuine disagreements or tensions and what they hinge on,
   - ends with a single recommended next step for the user.

Keep the whole thing readable for a junior developer: plain language, concrete, honest about
tradeoffs. Do not invent advisors or perspectives beyond those consulted.
