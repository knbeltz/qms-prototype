# Business Rules

> **Goal:** Provide a single, referenceable list of the business rules governing quote, supplier, pricing, recommendation, outcome, and workspace behavior in the QMS MVP. Rules are grouped by domain and numbered so they can be cited elsewhere (Domain Model, API specs, test plans).
>
> Source: [[MVP Scope]], Section 8.

---

# 1. Quote Rules

**QUOTE-01** — A quote belongs to exactly one supplier.

**QUOTE-02** — A quote must contain at least one material.

**QUOTE-03** — Every quote must have a unique identifier.

**QUOTE-04** — A quote must always have a status: Draft, Submitted, Countered, Accepted, Rejected, Expired, or Closed.

**QUOTE-05** — Only valid status transitions are allowed (e.g., a Closed quote cannot later be Submitted).

**QUOTE-06** — Every negotiation revision must be preserved.

**QUOTE-07** — Closed quotes cannot be edited.

**QUOTE-08** — Accepted quotes require a final negotiated purchase price.

**QUOTE-09** — A Draft quote that has never been submitted may be permanently deleted.

**QUOTE-10** — A Submitted, Countered, Accepted, Rejected, Expired, or Closed quote should generally not be permanently deleted, because it represents a real business event.

**QUOTE-11** — If a Submitted, Countered, Accepted, Rejected, Expired, or Closed quote was created by mistake, it should be marked Voided rather than deleted.

**QUOTE-12** — Voiding a quote requires a reason and must preserve the original record for audit/history purposes.

---

# 2. Supplier Rules

**SUPPLIER-01** — A supplier may have many quotes.

**SUPPLIER-02** — Deleting a supplier must not delete historical quotes.

**SUPPLIER-03** — Supplier statistics are derived from completed quotes.

**SUPPLIER-04** — Supplier history cannot be manually edited.

**SUPPLIER-05** — A supplier with no associated quotes or transactions may be permanently deleted by an authorized user.

**SUPPLIER-06** — A supplier with historical quotes or transactions cannot be permanently deleted.

**SUPPLIER-07** — A supplier with historical activity may instead be marked Inactive or Archived.

**SUPPLIER-08** — Archived suppliers remain visible in historical records but cannot be selected for new quotes unless reactivated.

---

# 3. Pricing Rules

**PRICING-01** — Every material must have exactly one default pricing strategy: Fixed Price or Benchmark Formula.

**PRICING-02** — Users may override the price produced by a material's default pricing strategy when authorized.

**PRICING-03** — When a price is overridden, the system must preserve the original calculated price, the overridden price, and the override reason.

**PRICING-04** — Every quote stores a snapshot of all pricing inputs and calculation results used to generate the purchase recommendation.

**PRICING-05** — When a quote is created, the system must preserve a snapshot of all material pricing parameters used in the calculation.

**PRICING-06** — Subsequent changes to material configuration must not modify historical quotes or their calculated recommendations.

**PRICING-07** — Every manual override of a system-generated pricing recommendation must record an override reason.

**PRICING-08** — The system should support standardized override reason categories with optional explanatory notes.

**PRICING-09** — The system-generated recommendation must always be preserved, even when overridden.

---

# 4. Recommendation Rules

**RECOMMENDATION-01** — Every purchase recommendation must include a transportation cost estimate.

**RECOMMENDATION-02** — Every transportation estimate must be calculated using the supplier location, destination yard, estimated shipment weight, and the company's configured transportation cost parameters.

**RECOMMENDATION-03** — The system must preserve and display the inputs used to calculate each transportation estimate, including supplier location, destination yard, estimated shipment weight, transportation rate, and any additional cost adjustments.

**RECOMMENDATION-04** — The recommendation engine must calculate the maximum purchase price that satisfies the company's configured profitability requirements, based on expected resale value and estimated costs.

**RECOMMENDATION-05** — The recommendation engine must calculate an expected gross margin based on the difference between estimated resale value and estimated costs.

**RECOMMENDATION-06** — The recommendation engine must evaluate every proposed purchase against the workspace's configured purchasing policy and notify the buyer whenever one or more policy thresholds are exceeded.

---

# 5. Outcome Rules

**OUTCOME-01** — Every completed quote records an outcome.

**OUTCOME-02** — Actual profitability is calculated after resale.

**OUTCOME-03** — Estimated profitability is never overwritten.

**OUTCOME-04** — All non-voided quotes contribute to supplier quote-history statistics.

**OUTCOME-05** — Accepted and rejected quotes contribute to negotiation and acceptance statistics.

**OUTCOME-06** — Closed transactions contribute to realized purchasing, volume, and profitability statistics.

---

# 6. Workspace & User Management Rules

**WORKSPACE-01** — Every workspace must have at least one user.

**WORKSPACE-02** — Every user within a workspace must be assigned exactly one role: Admin or Contributor.

**WORKSPACE-03** — Every workspace must have a name and at least one Admin.

**WORKSPACE-04** — Contributors may create, edit, and manage suppliers, quotes, materials, and other workspace data.

**WORKSPACE-05** — The purchasing policy must define the default target margin and minimum acceptable margin.

**WORKSPACE-06** — The workspace must define the transportation cost parameters used by the transportation estimator.

**WORKSPACE-07** — Changes to workspace purchasing policies apply only to future calculations and must not alter historical quotes.

**WORKSPACE-08** — The system must record when a workspace policy is changed, who changed it, and the previous and new values.

**WORKSPACE-09** — Only Admins may modify workspace-level purchasing policies.

**WORKSPACE-10** — Only Admins may invite or remove users from a workspace.

**WORKSPACE-11** — Only Admins may delete a workspace.

**WORKSPACE-12** — Deleting a workspace permanently removes all associated data.

**WORKSPACE-13** — A workspace must always contain at least one Admin. The last remaining Admin cannot remove themselves, or be removed, until another Admin has been assigned.

---

# Related Documents

- [[MVP Scope]] — original source for these rules (Section 8)
- [[Domain Model]] — entities these rules apply to
- [[Edge Cases]] — behavior when these rules are tested at their boundaries
