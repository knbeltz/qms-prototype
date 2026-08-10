# Product Vision 

> Source: [[MVP Scope]], [[PRD]], [[Product Iterations & Ideas Backlog]], [[Personas]], [[Business Rules]].

---

# 1. Product Vision Statement

*To be completed.*

---

# 2. Problem

Scrap buyers make high-value purchasing decisions dozens of times a day, but the process they use to make them is fundamentally broken:

**Information is fragmented.** To price a single load, a buyer needs current material prices, supplier history, transportation estimates, previous quotes, internal price sheets, and whatever lives in the ERP or accounting system. This information is scattered across spreadsheets, emails, scale software, and memory. Gathering it slows decisions and introduces errors.

**Margin protection depends on inconsistent, manual calculation.** Buyers are constantly balancing paying enough to win a load against preserving enough margin to stay profitable, while scrap prices move frequently. Without a standardized calculation, outdated assumptions quietly erode profitability.

**Organizational knowledge lives in people's heads, not in the company.** Whether a supplier is reliable, how hard they negotiate, or whether their loads are usually clean is tribal knowledge held by experienced buyers which is not an accessible company record.

**Decisions aren't captured well enough to learn from.** Companies typically know whether a quote was won or lost, but not why, whether it was actually profitable, whether transportation costs were accurate, or whether the pricing decision itself was good. Without structured historical data, purchasing doesn't get better over time but rather just repeats.

The result: every buyer answers "What should I pay?" a little differently, from a different set of facts, with no durable record of whether the answer was right.

---

# 3. Target Customer/User

**Primary customer:** Small-to-medium metal recycling companies (roughly 20–250 employees).

**Primary user:** The Scrap Buyer / Purchasing Agent — the person who receives inbound supplier calls, negotiates purchase prices, decides whether a load is profitable, coordinates pickups, and is measured on margin, throughput, and supplier relationships. See [[Personas]] for the full profile.

**Secondary users:**

- **Purchasing Manager** — oversees buyers and needs pricing consistency and team-level visibility.
- **Operations Manager** — coordinates pickup and transportation logistics tied to each quote.
- **CFO / Controller** — needs visibility into realized margin and purchasing performance without relying on disconnected spreadsheets.

**Secondary market (per [[PRD]]):** Large enterprise recyclers and multi-yard operations, once the core single-yard workflow is proven.

---

# 4. Value Proposition

The QMS centralizes the entire scrap purchasing process from supplier inquiry to finalized purchase into a single workflow, so that:

- Buyers calculate and justify purchase offers using standardized pricing assumptions instead of fragmented spreadsheets and manual math.
- Every quote preserves the assumptions, calculations, negotiation history, and final outcome behind it, so a purchasing decision can be reviewed and learned from later, not just remembered.
- Supplier history and quote history build themselves automatically as a byproduct of normal use whereby nobody has to maintain them separately.
- Management gets visibility into purchasing activity, decisions, and historical performance without chasing down spreadsheets or paper records.

What becomes meaningfully better: a buyer can answer "What should I pay?" consistently and defensibly, in one place, in minutes and the company gets smarter about purchasing with every quote it closes.

---

# 5. Product Principles

**Explainability over black-box output.**
The recommendation engine runs on deterministic, configured business rules. This refers to a benchmark price × multiplier + adjustments, not machine-learning prediction. A buyer should always be able to see exactly which benchmark, rule, and adjustment produced a number. (See [[Product Iterations & Ideas Backlog]], Hybrid Material Pricing Engine.)

**The system recommends; the human decides.**
Recommendations, warnings, and later AI-assisted suggestions inform the buyer's judgment; they don't replace it. Overrides are always allowed, and the system exists to make a good decision easier, not to make the decision automatically. Automated negotiation is explicitly out of scope for this reason (see [[MVP Scope]], Section 5).

**Nothing important is ever silently overwritten.**
System estimates, overrides, policy values, and negotiation events are all preserved, not replaced, when something changes. A quote must always reflect the exact assumptions that were true when it was made, even after materials, policies, or benchmarks are later updated. (See [[Business Rules]], Pricing and Outcome rules.)

**Every decision is auditable.**
Who changed what, when, and why is recorded. This includes policy changes, price overrides, voided quotes, role changes. History exists to be reviewed, not just retained.

**Workflow simplicity is a feature.**
The default path of selecting a supplier, material, and receiving a recommendation, should require no extra input unless the buyer wants to change an assumption. Complexity (multiple benchmark sources, configurable adjustments, administrative rules) should live behind the scenes, not in the buyer's daily workflow.

**Consistency beats cleverness.**
The goal of Version 1 is a reliable, standardized calculation every buyer uses the same way and not the most sophisticated pricing model possible. Sophistication is only added once it can be justified by real historical data.

---

# 6. Long-Term Product Direction

**Smarter pricing, grounded in the company's own data.**
The Version 1 pricing formula (benchmark × multiplier + adjustments) is a deliberate placeholder. Once enough completed quotes exist, the static multiplier can be replaced by a model informed by material, quality, region, volume, historical transactions, and market conditions without changing the rest of the quote workflow. (See [[Product Iterations & Ideas Backlog]], "Future Iteration.")

**AI-assisted negotiation capture.**
Transcribe and structure supplier phone calls to extract offers, counteroffers, and outcomes automatically, with the buyer reviewing and confirming every AI-generated update before it becomes part of the record. Deferred to Version 2 until the core quote and negotiation data model is stable.

**Predictive purchasing intelligence.**
Once sufficient negotiation and outcome history accumulates: acceptance-probability prediction, supplier risk scoring, typical counteroffer behavior by supplier, and buyer coaching based on what separates a won quote from a lost one.

**Deeper integrations.**
ERP and accounting systems, mapping/distance providers, commodity market data feeds (e.g., Fastmarkets), and scale software — reducing manual re-entry without the QMS becoming any of those systems itself.

**Organizational and network effects.**
Every completed quote makes the company's own purchasing data more valuable. Long-term, aggregated (and appropriately anonymized) purchasing data across recyclers could position the QMS as shared purchasing intelligence for the industry, not just a system of record for one company.

---

# 7. Non-Goals / Boundaries

**Not an autonomous purchasing agent.** The system will not make or submit purchasing decisions without a human buyer reviewing and confirming them. This applies to today's recommendation engine and to any future AI-assisted capability. Financial decisions are never updated automatically without user review.

**Not a marketplace.** The QMS helps one company's buyers make better purchasing decisions. It does not match buyers with sellers, list material for sale, or facilitate transactions between third parties.

**Not an ERP or accounting system.** The QMS is a system of record for purchasing decisions and their outcomes. It integrates with ERP and accounting systems over time, but it does not aim to replace general ledger, invoicing, or financial reporting functionality.

**Not a commodity trading or forecasting platform.** The system consumes benchmark prices as configured inputs; it does not aim to predict commodity markets or serve as a trading tool.

**Not an inventory or warehouse management system.** The QMS tracks purchasing decisions and their outcomes, not physical inventory levels, warehouse placement, or stock optimization.

Some of these pricing predictions, ERP integration, and forecasting in particular are deferred rather than permanently rejected (see [[MVP Scope]], Section 5). The boundary is about what the product's core identity is, not a permanent ban on every adjacent capability.

---

# Related Documents

- [[MVP Scope]] — detailed scope this vision is grounded in
- [[PRD]] — elevator pitch, current workflow, and success metrics
- [[Personas]] — full detail on the primary and secondary users referenced above
- [[Business Rules]] — the rules that enforce the auditability and human-control principles
- [[Product Iterations & Ideas Backlog]] — source for long-term direction ideas, not yet approved
