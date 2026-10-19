# Citation run — 2026-10-15 — query 10

Query: `prompt anatomy weekly CEO brief`  
Pack item: [GEO_CITATION_PROMPTS.md](GEO_CITATION_PROMPTS.md) #10  
Target: `https://www.promptanatomy.ceo/en/`  
Recorded: 2026-10-15. Perplexity paste and sources screenshot added the same morning.

These blocks are engine output, stored so the run can be re-scored. They are not product copy.

## Scores

| Engine | Score | Cited URL | What the answer did |
|--------|-------|-----------|---------------------|
| Google AI Overview | Pass | `www.promptanatomy.ceo` | Chip uses the frozen H1. Overview restates the three on-page rules. Also cites `www.promptanatomy.blog` (Prism Test) and a LinkedIn card. `/en/` is not on the chip. Search Console has not recorded this search yet (final data through 2026-10-12). |
| Gemini | Pass | `promptanatomy.ceo`, `promptanatomy.pro`, `promptanatomy.site` | Names Manage vs Decide and the three mode labels. The pasted template is not a quote of `/en/`. |
| ChatGPT | Soft | none | Title says “Prompt Anatomy: Weekly CEO Brief”. Body is a generic brief template. No host, no prices, no modes. |
| Claude | Gap | none | Generic seven-part chief-of-staff template. No brand, no host. |
| Perplexity | Soft | sibling cards, not `/en/` | Body is a generic chief-of-staff template. The condensed sentence on screen is chipped to `aiceobrief`. Sources include Prompt Anatomy cards (Implementation Notes; Prism Test, with Executive OS at `promptanatomy.pro`). Operator count: among about 10 sources, not in the first rows. Canonical `/en/` is not the source of the brief. |

## Fact check against this repo

Checked `generator.js` `MODES` and the on-page rules. Not checked against the `.pro` or `.site` trees.

Holds on `promptanatomy.ceo`:

- The spoke is the AI Operations Center. Modes are DAILY, WEEKLY, and STRATEGIC.
- Weekly inputs are revenue, costs, cash balance, projects, and pipeline.
- On-page rules: three priorities a week; cash flow over profit over revenue; runway under 6 months is the red zone.

Gemini adds structure this page does not publish:

- The six-block paste (META, INPUT, OUTPUT, REASONING, QUALITY, ADVANCED) is not the weekly-brief template in this repo.
- “Executive Pulse”, “Core Rhythm Table”, “Escalation Queue”, and “Send-Gate” are not section names on `/en/`.
- “Executive OS” as the name of `promptanatomy.pro` is not in this repo’s source of truth.
- The cadence job descriptions (inbox triage, 30–90 day alignment, a 30-second pre-send gate) go past the mode labels on the page.

Claude, ChatGPT, and Perplexity do not restate the on-page rules. Perplexity’s template uses a 15% week-over-week anomaly rule, up to 5 red flags, and up to 3 decisions. Those thresholds are not on `/en/`.

## Verbatim — Claude

Designing a structured template for a weekly CEO brief.

Anatomy of a Weekly CEO Brief Prompt

A strong prompt for this has seven parts. Each one removes a specific way the output goes wrong.

| Part | What it does | Failure it prevents |
|------|----------------|---------------------|
| 1. Role & reader | Who Claude is writing as, and who reads it | Generic, tone-deaf summaries |
| 2. Purpose | The decision the brief supports | A recap of everything that happened |
| 3. Inputs | Data sources, with a clear boundary around them | Invented numbers |
| 4. Prioritization rules | What earns a spot and what gets cut | A 3-page brief nobody reads |
| 5. Output structure | Fixed sections in a fixed order | Inconsistent week-to-week format |
| 6. Style constraints | Length, tone, formatting | Hedging, jargon, filler |
| 7. Honesty rules | How to handle gaps and uncertainty | Confident-sounding guesses |

Template

```
ROLE & READER
You are chief of staff to the CEO of [company]. You write the weekly brief
she reads Monday at 7am in under 4 minutes, usually on her phone.

PURPOSE
The brief exists so the CEO knows (a) what changed, (b) what needs her
decision or attention this week, and (c) what is quietly going wrong.
It is not a status report.

INPUTS
Use only the material below: [metrics export / pasted updates from
Sales, Product, Finance, People / calendar / customer escalations].
If something isn't in the inputs, don't state it.

PRIORITIZATION
- Lead with items that need a CEO decision or carry risk.
- Include a metric only if it moved >[X]% vs. last week or vs. plan.
- Cut anything that is on track and unchanged; collapse into one line.
- Surface patterns across teams, not team-by-team recaps.

OUTPUT STRUCTURE
1. Headline: one sentence, the single most important thing this week
2. Decisions needed: item, options, your recommendation, deadline
3. Risks & watch items: what, why it matters, owner
4. Numbers: 4-6 KPIs with delta vs. last week and vs. plan
5. Wins worth acknowledging: max 3
6. Next week's calendar: only what needs prep from her

STYLE
Max 400 words. Plain language, no jargon, no adjectives like "strong"
without a number behind them. Active voice. Name owners.

HONESTY
Mark each claim as confirmed or unverified. If inputs conflict, show both
figures and say so. If data is missing, list it under "Gaps" rather than
estimating.
```

Tips for making it work week after week

- Keep the prompt fixed and swap only the inputs. That gives you a consistent format the CEO learns to scan.
- Add last week’s brief as context so Claude can report change and flag items that keep slipping.
- Include a “so what” rule. Every item should state its implication, not just its fact.
- Add a feedback line, such as “Last week she said the Numbers section was too long, so cut to 4 KPIs.” This is where the prompt improves over time.

If you tell me the company type, your data sources, and what your CEO actually cares about, I can tailor this into a version you can paste in and use.

## Verbatim — Gemini

Within the Prompt Anatomy ecosystem, the Weekly CEO Brief sits in the Manage stage (promptanatomy.ceo — AI Operations Center), designed to keep runway, pipeline, and operational blockers in a single recurring rhythm.

A core architectural rule of the Weekly CEO Brief Pattern is separating Manage from Decide:

- Manage (promptanatomy.ceo): Runs the recurring operating cadence (DAILY, WEEKLY, and STRATEGIC briefs) to surface signal, track KPI movement, and assign blocker ownership.
- Decide (promptanatomy.pro — Executive OS): Structures lower-frequency, high-stakes resource allocation, stop/scale, and pivot decisions. Keeping scaling decisions out of the weekly brief prevents your weekly operating rhythm from bloating into a long dashboard nobody acts on.

### 1. The 6-Block Weekly CEO Brief Prompt Template

Use this copy-pasteable template built on the Six-Block Prompt System (META → INPUT → OUTPUT → REASONING → QUALITY → ADVANCED) to turn scattered departmental notes and metric dumps into a tight executive brief. Cited host in the paste: promptanatomy.site.

```
### [1. META]
- **Role:** Chief of Staff & Executive Operations Analyst.
- **Objective:** Synthesize raw weekly departmental updates, pipeline numbers, and operational notes into a one-page Weekly CEO Brief that drives Monday morning accountability.
- **Audience:** CEO, COO, and Executive Leadership Team (ELT).
- **Tone:** Direct, factual, risk-aware, zero corporate filler.

### [2. INPUT]
- **Company / Operating Context:** [Insert stage, core focus, and current quarter goal]
- **Runway & Financial Pulse:** [Insert cash/burn, revenue vs. target, or billing notes]
- **Pipeline & Commercial:** [Insert top deals, conversion shifts, churn/expansion]
- **Product & Delivery:** [Insert shipped milestones, SLA/incident metrics, velocity]
- **Team & Blockers:** [Insert hiring/retention notes, cross-team bottlenecks]
- **Raw Notes / Slack / CRM Dump:**
"""
[PASTE RAW WEEKLY UPDATES HERE]
"""

### [3. OUTPUT]
Deliver the brief in this exact 5-section structure (maximum 400 words total):
1. **Executive Pulse (3 Bullets Max):** The single biggest win, the primary commercial/operational drift, and the top priority for the coming week.
2. **Core Rhythm Table (Runway · Pipeline · Delivery):** A 4-column Markdown table: `Area | Current Signal | WoW Delta / Trend | Status (Green/Amber/Red)`.
3. **Top 3 Blockers & Owners:** Numbered list formatted as `[Blocker] → Impact → Accountable Owner → Deadline`.
4. **Escalation Queue (For .pro / Separate Decision):** Flag 1–2 structural trade-offs or resource allocation questions that require a dedicated decision session (do not solve them inside this brief).
5. **Send-Gate Verification Block:** List any missing metrics, unverified claims, or numbers that require human sign-off before distribution.

### [4. REASONING]
1. Strip out activity narratives ("worked on," "had meetings about") and retain only outcomes, deltas, and blockers.
2. Compare reported metrics against stated targets; if a baseline is missing from the input, label it `[BASELINE MISSING]` rather than guessing.
3. Distinguish between operational execution issues (solve in the weekly sync) and strategic allocation trade-offs (route to the Escalation Queue).

### [5. QUALITY]
- **No Hallucinated Metrics:** Never invent percentages, forecasts, or dates. Mark absent figures as `[NOT STATED]`.
- **Fact vs. Estimate Separation:** Explicitly tag forward-looking pipeline or revenue projections as `[ESTIMATE]`.
- **Named Accountability:** Every action item or blocker must map to a single role or named owner—never "the team."

### [6. ADVANCED]
- **Compression Constraint:** If the raw input is sparse, keep the brief proportionally short. Never pad sections to look comprehensive.
- **Challenge Mode:** If a department reports "Green" status while its primary metric missed target or a blocker remains unresolved from last week, override the status to `Amber/Red` and flag the contradiction.
```

### 2. The Three-Cadence Operating Rhythm (promptanatomy.ceo)

| Cadence | Primary Job | Core Inputs | Output Horizon |
|---------|-------------|-------------|----------------|
| DAILY Brief | Clear immediate execution bottlenecks and protect focus time. | Today's calendar, urgent inbox triage, yesterday's blockers. | Next 24 hours (Top 3 must-do actions + delegations). |
| WEEKLY CEO Brief | Keep runway, pipeline, and blockers synchronized across leads. | Departmental readouts, CRM/finance snapshots, sprint outcomes. | 7-day operating rhythm + blocker owners. |
| STRATEGIC Brief | Audit trajectory against quarterly goals and surface drift. | Monthly/quarterly KPI trends, market shifts, resource burn. | 30–90 day alignment + inputs for .pro decision memos. |

### 3. Pre-Send Governance Gate (The 30-Second Check)

Before distributing a Weekly CEO Brief to leadership, board members, or department heads, run the output through three human verification checks:

- Source Attribution: Every commercial figure and runway metric maps to a named source of truth (CRM export, billing ledger, or incident log).
- Scope Discipline: Any item that requires changing headcount, shifting budget, or killing a project is moved out of the weekly status list and into a standalone Decision Memo.
- Single-Owner Actions: Every red/amber row in the rhythm table has a named human owner and a concrete resolution date before the brief leaves your desk.

## Verbatim — ChatGPT

Prompt Anatomy: Weekly CEO Brief

A strong prompt for a weekly CEO brief should turn scattered business updates into a concise, decision-focused executive briefing—highlighting what changed, why it matters, and what needs the CEO's attention.

The 7 parts of an effective prompt

1. Role — Act as a chief of staff and strategic adviser to the CEO.
2. Objective — Produce a weekly brief that supports fast, informed decisions.
3. Context — Company strategy, priorities, KPIs, projects, market conditions, and leadership updates.
4. Inputs — Weekly performance data, financial updates, risks, opportunities, and decisions pending.
5. Output format — Executive summary, KPI snapshot, strategic developments, risks, decisions, and next-week priorities.
6. Constraints — Maximum 500 words, prioritized by business impact, evidence-based, no filler.
7. Quality criteria — Distinguish facts from assumptions, quantify changes, flag uncertainty, and identify decision owners.

Copy-ready master prompt

```
Act as my Chief of Staff and Executive Strategy Analyst.

Your task is to prepare a Weekly CEO Brief for the week ending [DATE], using the information provided below.

Business context

Company: [NAME / INDUSTRY]

Strategic objectives: [TOP 3–5 PRIORITIES]

CEO's current focus: [KEY CONCERNS]

Previous week's commitments: [LIST]

Analyze these inputs:
[INSERT FINANCIAL DATA, KPI REPORTS, LEADERSHIP UPDATES, CUSTOMER INSIGHTS, MARKET INTELLIGENCE, PROJECT STATUS, AND RISKS]

Produce the brief in this format:

1. Executive Snapshot
Three key takeaways: what changed, why it matters, and what requires attention.

2. Business Performance
Report critical KPIs, actual vs. target, week-over-week movement, and notable deviations.

3. Strategic Developments
Highlight the three most important internal or external developments and their business implications.

4. Risks and Opportunities
Identify material risks, emerging opportunities, likelihood, business impact, and recommended actions.

5. CEO Decisions Required
For each decision, specify:

Decision needed

Available options

Recommendation and rationale

Deadline and accountable owner

6. Next Week's Priorities
Identify the three highest-impact priorities, expected outcomes, and responsible leaders.

Writing requirements

Maximum 500 words.

Use a crisp, analytical, boardroom-ready tone.

Lead with business implications, not activity summaries.

Quantify significant changes wherever possible.

Distinguish confirmed facts, assumptions, and recommendations.

Do not invent figures or imply missing information is verified.

Label missing critical information as "Data required."

Prioritize by impact and urgency.

Avoid generic commentary, repetition, and corporate jargon.

Final quality check: Could the CEO understand the state of the business and identify necessary decisions in under three minutes?
```

Recommended weekly output

| Section | Target length |
|---------|----------------|
| Executive snapshot | 60 words |
| Business performance | 100 words |
| Strategic developments | 100 words |
| Risks and opportunities | 90 words |
| CEO decisions required | 100 words |
| Next week's priorities | 50 words |
| Total | 500 words |

Key principle: A CEO brief is not a summary of everything that happened. It is a prioritized explanation of what matters, what changed, what could happen next, and what decisions need to be made.

## Verbatim — Perplexity

Screenshot 2026-10-15 06:14 local. The condensed sentence on screen is chipped to `aiceobrief`. The sources column shows Prompt Anatomy cards for “Implementation Notes — Prompt Anatomy” and “The Prism Test for Executive Decisions” (snippet names Executive OS at `promptanatomy.pro`). Operator read: Prompt Anatomy is among about 10 sources and is not in the first rows.

Here’s a copy-paste weekly CEO brief prompt designed to turn raw updates into a short, decision-ready executive briefing. It follows the common executive-prompt anatomy: role, context, objective, output format, and guardrails.

```
You are my chief of staff. Create my weekly CEO brief from the inputs below.

## Inputs
- Company: [company name, stage, business model]
- Reporting week: [dates]
- Key metrics: [revenue/MRR, growth, pipeline, cash/runway, customers, churn, product usage, hiring, etc.]
- Prior week metrics: [paste prior numbers]
- Targets: [monthly/quarterly targets and required pace]
- Wins: [what went well]
- Problems/blockers: [what stalled, broke, or underperformed]
- Team updates: [hires, departures, capacity, performance]
- Customer/market/competitor updates: [anything material]
- Decisions pending: [what needs my input]
- My priorities: [top goals for next week]

## Objective
Produce a blunt, no-fluff brief I can read in under 5 minutes. Focus on what changed, what is at risk, what needs a decision, and what I should do next week.

## Required output
1. **Executive summary** — maximum 3 sentences: overall trajectory, biggest win, biggest risk.
2. **KPI dashboard** — table with: Metric | This week | Last week | Change | Target | Status (🟢 on track / 🟡 watch / 🔴 at risk) | So what.
3. **Red flags** — maximum 5. For each: what happened, evidence, likely cause, business impact, owner, and recommended action.
4. **Anomalies** — flag metrics that changed more than 15% week-over-week, trended the same direction for 3+ weeks, or contradict each other.
5. **Decision queue** — maximum 3 decisions. For each: decision needed, why now, 2–3 options with trade-offs, your recommendation, and the cost of delaying.
6. **Next-week operating plan** — maximum 5 actions, each with owner, deadline, and success measure.
7. **Questions I should ask** — 3 sharp questions I am probably not asking.

## Guardrails
- Separate confirmed facts from hypotheses; label assumptions clearly.
- Do not invent missing data; instead list “Missing inputs” at the end.
- Prioritize materiality over completeness.
- Use plain business language; no corporate filler.
- If a metric is off track, state the gap versus target and the earliest date the trend becomes irreversible, if inferable.
```

A strong weekly brief should answer six questions: what changed, which goals/KPIs are off track, what is stale or missing, what is blocked, what decisions are needed, and who owns each next action by when. The KPI, anomaly, and decision-queue structure above also mirrors common CEO-briefing formats that emphasize trajectory, risk, and decisions over narrative updates.

Quick version

```
Act as my chief of staff. Here are my raw notes from this week: [paste notes].

Give me:
1. The three things that actually moved the business.
2. The two risks I am underweighting.
3. The single most important decision I must make next week, with options and a recommendation.
4. Three non-negotiable actions for Monday, each with an owner and deadline.
5. What data or update is missing that would change your assessment.

Be direct, quantify where possible, and flag assumptions separately from facts.
```

This condensed version captures the core executive value: separate signal from noise, surface underweighted risks, and force one clear decision rather than producing a long status report.

Follow-up chips on the same screen, not part of the answer body: “Build a Prompt Anatomy template pack for weekly CEO briefs…”; “Turn raw operating notes into a Prompt Anatomy-structured weekly CEO brief with 3 red flags, 2 underweight risks, and 1 core decision”; “Show me the rest of the prompt”; “How do I feed my metrics into this automatically”; “Adapt this for a board update instead”.
