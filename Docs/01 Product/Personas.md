> **Goal:** Describe who uses the QMS and what they need from it.
>
> Source: [[MVP Scope]], Sections 1, 3, and 6.

---

# Primary Persona

## Scrap Buyer

**Titled in MVP Scope as:** "Scrap Buyer / Purchasing Manager" (Section 1) and "Scrap Buyer / Purchasing Agent" (Section 6) — used interchangeably in source material.

**Summary**

The frontline, daily user of the QMS. Works at a small-to-medium metal recycling company (roughly 20–250 employees) and is responsible for buying inbound scrap and negotiating purchase prices. Makes dozens of purchasing decisions every day.

**Core Question**

> "A supplier just called. What should I pay?"

**Responsibilities**

- Receiving supplier inquiries and purchase opportunities
- Determining an appropriate purchase price for incoming material
- Negotiating purchase offers with suppliers
- Coordinating transportation or pickup requirements
- Recording purchasing decisions and quote outcomes
- Maintaining profitable purchasing decisions while remaining competitive
- Building and maintaining relationships with suppliers
- Is measured on margin, throughput, and supplier relationships

**Goals**

- Confidently determine a profitable purchase price
- Negotiate with the supplier and record the outcome
- Complete the entire quote lifecycle without switching between spreadsheets or systems
- Protect company margins while remaining competitive

**Pain Points**

*Fragmented information*
Pricing a load requires pulling data from multiple places — current material prices, supplier history, transportation estimates, previous quotes, internal price sheets, and ERP or accounting systems. Scattered information slows decisions and increases errors.

*Margin protection under pressure*
The buyer constantly balances paying enough to win the load against preserving enough margin to stay profitable, while scrap prices move frequently and can quickly erode outdated assumptions.

*Organizational knowledge lives in people's heads*
Questions like "Is this supplier reliable?", "How much do they usually negotiate?", or "Are their loads typically clean?" depend on memory rather than accessible company records.

*Decisions are difficult to learn from*
After a quote closes, the company knows whether it won or lost — but doesn't systematically capture why it was won, whether it was actually profitable, or whether the pricing decision was good.

**Current Workflow (Before QMS)**

1. A supplier contacts the buyer with material available for sale.
2. The buyer gathers information about material, quantity, location, and pickup requirements.
3. The buyer references multiple sources: spreadsheets, price sheets, emails, previous quotes, ERP systems, personal experience.
4. The buyer estimates transportation costs, resale value, and expected profitability.
5. The buyer negotiates a purchase price with the supplier.
6. The buyer records the outcome using existing company processes (spreadsheets, paper forms, accounting software, or ERP).
7. Historical information is referenced manually during future negotiations.

**System Role**

Typically a Contributor per [[Business Rules]] (WORKSPACE-04) — creates and manages quotes, suppliers, and materials. May hold Admin if also responsible for workspace setup or purchasing policy.

---

# Secondary Personas

MVP Scope Section 1 names Purchasing Managers, Operations Managers, and CFO/Controller as secondary users but doesn't describe their responsibilities or workflows in the same depth as the primary Scrap Buyer. The personas below are grounded only in the capabilities MVP Scope actually commits to — mainly Dashboard & Reporting and Quote Outcome Tracking — rather than assumed detail.

## Purchasing Manager

**Summary**

Oversees one or more scrap buyers rather than negotiating every quote personally. Shares the buyer's core goals at a team level — consistent pricing discipline, protected margins, and predictable purchasing outcomes across the group.

**Goals**

- Ensure buyers price loads consistently, using standardized assumptions rather than personal judgment
- Monitor purchasing activity and outcomes across the team
- Step in on high-value or exception-driven purchasing decisions

**What They Need From the System**

- Visibility into quote pipeline and buyer performance (Dashboard & Reporting)
- Confidence that pricing guidelines are being followed (policy warnings, override tracking)

**System Role**

Admin or Contributor, depending on whether they also configure workspace-level purchasing policy.

---

## Operations Manager

**Summary**

Coordinates the logistics side of purchasing — pickups, transportation, and delivery — rather than the pricing negotiation itself.

**Goals**

- Confirm pickup and delivery details are accurate and up to date
- Understand the transportation cost assumptions behind each quote

**What They Need From the System**

- Visibility into load details, pickup requirements, and delivery records
- Accurate transportation estimates tied to each quote

**System Role**

Contributor, scoped primarily to delivery and logistics data.

---

## CFO / Controller

**Summary**

Not involved in day-to-day negotiation. Cares about the financial outcome of the purchasing function as a whole — realized margin, profitability trends, and whether purchasing decisions are protecting the business.

**Goals**

- See realized vs. estimated profitability across quotes
- Track purchasing volume and margin trends over time
- Trust that historical financial data hasn't been altered after the fact

**What They Need From the System**

- Dashboard and reporting views (quote outcomes, realized margin, purchasing volume)
- Confidence in the system's immutability guarantees for closed quotes and historical pricing (see [[Business Rules]])

**System Role**

Not explicitly defined in MVP Scope — the current permission model only supports Admin and Contributor (WORKSPACE-02 in [[Business Rules]]). A CFO/Controller likely needs read-only access, which is a gap worth resolving; see [[Open Questions]].

---

# Related Documents

- [[MVP Scope]] — Sections 1 (Target User), 3 (Primary User Scenario), and 6 (Primary User)
- [[Business Rules]] — Workspace & User Management rules governing system roles
- [[User Journey]] — step-by-step walkthrough of the primary persona's workflow in the QMS
