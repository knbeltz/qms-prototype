Purpose: Capture ideas, improvements, research questions, and future iterations without cluttering the PRD. Nothing in this document is considered approved until it is moved into the PRD.

---

# **How to Use This Document**

Each idea should answer four questions:

1. What is the idea?
2. Why might it be valuable?
3. What problem does it solve?
4. Is it worth building?

---

# **Status Legend**

- 💡 Idea
- 🔍 Researching
- 📝 Designing
- 🚧 In Progress
- ✅ Added to PRD
- ❌ Rejected
- ⏸️ Deferred

---

# **Current Ideas**

---
# **Hybrid Material Pricing Engine**

**Status**

📝 Designing

**Date**

2026-08-07

**Category**

Product / Pricing / Architecture

---

## **Description**

Version 1 will include a lightweight hybrid material pricing engine that estimates a material’s expected resale value using a combination of:

1. External or manually entered benchmark prices
2. Company-configured material pricing rules
3. Material-specific adjustments
4. Manual buyer or manager overrides

The purpose is not to perfectly predict the resale price. The purpose is to provide buyers with a consistent, explainable starting estimate while allowing human judgment when better information exists.

---

# **Version 1 Goal**

Given a material and current market benchmark, the system should calculate an estimated resale price that can be used as an input into the purchase quote calculation.

The user should always be able to see:

- The benchmark price used
- The pricing rule applied
- Any adjustments applied
- The calculated estimate
- Any manual override
- The final resale price assumption used in the quote

---

# **Pricing Flow**

```text
Material Selected
        │
        ▼
Retrieve Benchmark Price
        │
        ▼
Apply Material Pricing Rule
        │
        ▼
Apply Configured Adjustments
        │
        ▼
Estimated Resale Price
        │
        ▼
Optional Human Override
        │
        ▼
Final Resale Price Assumption
        │
        ▼
Quote Calculation
```

---

# **Version 1 Pricing Methods**

Each material can use one of two pricing methods.

## **Method 1 — Fixed Internal Price**

A manager manually maintains the expected resale price.

Example:

```text
Material:
6063 Aluminum Extrusion

Pricing Method:
Fixed Price

Current Price:
$0.96/lb
```

This should remain available because the recycler may have a known mill offer that is better than any external estimate.

---

## **Method 2 — Benchmark Formula**

The resale estimate is calculated from a benchmark price.

Basic formula:

```text
Estimated Resale Price
=
Benchmark Price
× Material Multiplier
+ Fixed Adjustment
```

Example:

```text
Benchmark Aluminum Price:
$1.20/lb

6063 Multiplier:
0.80

Fixed Adjustment:
-$0.01/lb

Estimated Resale Price:

($1.20 × 0.80) - $0.01
=
$0.95/lb
```

---

# **Material Configuration**

Each material should store its pricing configuration.

Example:

```text
Material:
6063 Aluminum Extrusion

Pricing Method:
Benchmark Formula

Benchmark:
Aluminum

Multiplier:
0.80

Fixed Adjustment:
-$0.01/lb

Default Processing Cost:
$0.045/lb

Default Quality Allowance:
$0.015/lb

Target Margin:
$0.060/lb
```

Another material could use:

```text
Material:
Copper #1

Pricing Method:
Benchmark Formula

Benchmark:
Copper

Multiplier:
0.92

Fixed Adjustment:
-$0.03/lb
```

The system should not assume that every material uses the same multiplier or formula.

---

# **Benchmark Price Sources**

Version 1 should allow multiple benchmark sources without requiring all of them to be automated.

## **Manual Benchmark**

A manager enters the benchmark price.

Example:

```text
Aluminum Benchmark:
$1.20/lb

Updated:
August 7, 2026
```

This is the simplest fallback.

---

## **External Benchmark**

If a suitable API is available, the application can retrieve the benchmark automatically.

Example:

```text
Aluminum Benchmark

Source:
External Market Data

Current:
$1.20/lb

Last Updated:
10:32 AM
```

The external benchmark is a reference price and should not be presented as the actual resale price of the scrap material.

---

# **Adjustments**

Version 1 should support simple, explicit adjustments rather than machine learning.

Possible adjustments include:

## **Material Adjustment**

Built directly into the material configuration.

Example:

```text
6063 Extrusion

Multiplier:
80% of aluminum benchmark
```

---

## **Quality Adjustment**

The buyer can adjust the price based on the expected condition of the load.

Example options:

```text
Clean:
$0.00/lb

Minor contamination:
-$0.02/lb

Moderate contamination:
-$0.05/lb

Heavy contamination:
Manual review
```

These values should be configurable by the company rather than universally hard-coded.

---

## **Other Adjustment**

Allow an optional manual adjustment for circumstances not represented elsewhere.

Example:

```text
Market Adjustment:
+$0.015/lb

Reason:
Current mill demand is unusually strong.
```

---

# **Pricing Calculation**

Example:

```text
Aluminum Benchmark:
$1.20/lb

Material Multiplier:
0.80

Base Material Estimate:
$0.96/lb

Fixed Material Adjustment:
-$0.01/lb

Quality Adjustment:
-$0.02/lb

--------------------------------

System Estimated Resale Price:
$0.93/lb
```

The system then uses:

```text
$0.93/lb
```

as the expected resale value when calculating the purchase recommendation.

---

# **Manual Override**

The buyer or manager must be able to override the calculated estimate.

Example:

```text
System Estimate:
$0.93/lb

Override:
$0.97/lb

Reason:
Mill A confirmed a $0.97/lb purchase price today.
```

The system should preserve both values.

Do not overwrite the original system estimate.

Store:

- System-estimated price
- Override price
- Override reason
- User who performed the override
- Timestamp
- Final price used

---

# **Quote Snapshot**

Every quote must store the pricing information that existed when the quote was created.

Example:

```text
Benchmark:
$1.20/lb

Multiplier:
0.80

Quality Adjustment:
-$0.02/lb

System Estimate:
$0.93/lb

Manual Override:
$0.97/lb

Final Resale Assumption:
$0.97/lb
```

Future changes to the material pricing configuration must not alter historical quotes.

---

# **User Experience**

When creating a quote, the buyer selects:

```text
Material:
6063 Aluminum Extrusion
```

The application automatically displays:

```text
Expected Resale Value

$0.93/lb

Based on:
Aluminum benchmark:      $1.20
Material multiplier:      80%
Material adjustment:    -$0.01
Quality adjustment:     -$0.02
```

The buyer can then choose:

Use Estimate

or

Override Price

The workflow should normally require no additional input unless the buyer wants to change the assumptions.

---

# **Administrative Interface**

Managers should be able to configure:

- Available materials
- Pricing method
- Benchmark association
- Material multiplier
- Fixed adjustment
- Quality adjustment options
- Processing costs
- Target margins

This allows each recycling company to configure the engine according to its own purchasing practices.

---

# **Version 1 Boundaries**

Version 1 WILL include:

- Fixed-price materials
- Benchmark-formula materials
- Manual benchmark entry
- Optional external benchmark integration
- Configurable multipliers
- Configurable fixed adjustments
- Simple quality adjustments
- Manual overrides
- Override reasons
- Historical pricing snapshots

Version 1 WILL NOT include:

- Machine-learning resale-price prediction
- Automatic material classification
- Dynamic multiplier learning
- Commodity price forecasting
- Competitor-price prediction
- Inventory-based resale-price adjustments
- Automatic optimization based on historical transactions

---

# **Data to Collect for Future Versions**

Every completed quote should preserve:

- Benchmark price
- Material
- Pricing formula
- Multiplier
- Adjustments
- System estimate
- Human override
- Final resale assumption
- Actual resale price
- Date
- Quantity
- Quality observations

This data can later be used to answer:

How accurate is our pricing formula?

For example:

```text
System Estimate:
$0.93/lb

Actual Resale:
$0.96/lb

Error:
+$0.03/lb
```

Over hundreds of transactions, the company can determine whether its configured multipliers and adjustments should change.

---

# **Future Iteration**

Once sufficient historical data exists, the static multiplier can potentially be replaced by a learned pricing model.

Version 1:

```text
Benchmark
×
Configured Multiplier
+
Adjustments
```

Future:

```text
Benchmark
+
Material
+
Quality
+
Region
+
Volume
+
Historical Transactions
+
Market Conditions

↓

Predicted Resale Value
```

The rest of the quote-management system should not need to change when this happens.

---

# **Design Principle**

The pricing engine should answer two separate questions:

**System question:**

Based on our configured rules and available market information, what do we estimate this material can be resold for?

**Human question:**

Do I know something that makes this estimate inaccurate?

Version 1 should combine both rather than attempting to replace buyer judgment.

---

# **AI-Assisted Negotiation Capture**

**Status**

💡 Idea

**Date**

2026-08-07

**Category**

AI / Product / Workflow Automation

---

## **Description**

Automatically capture and structure supplier negotiations by transcribing authorized phone calls and extracting important negotiation events using AI.

Instead of requiring buyers to manually update quotes after every phone conversation, the system should assist by identifying key negotiation outcomes and proposing updates to the quote.

The buyer remains responsible for reviewing and confirming all AI-generated updates before they become part of the official quote record.

---

## **Problem**

Buyers currently spend additional time recording negotiations after phone calls.

This creates several problems:

- Important negotiation details may be forgotten.
- Counteroffers are not consistently recorded.
- Historical negotiation data is incomplete.
- Administrative work increases after every supplier conversation.
- Valuable purchasing knowledge is lost over time.

---

## **Proposed Solution**

During an authorized supplier phone call:

1. Capture the audio stream.
2. Generate a live or post-call transcript.
3. Use AI to identify important negotiation events.
4. Present extracted information to the buyer for review.
5. Update the quote after buyer confirmation.

---

## **Example Workflow**

```text
Supplier Call
        │
        ▼
Speech-to-Text
        │
        ▼
AI Transcript Analysis
        │
        ▼
Extract Negotiation Events
        │
        ▼
Buyer Reviews
        │
        ▼
Update Quote History
```

---

## **Information to Extract**

Potential structured fields include:

### **Quote Information**

- Material
- Estimated quantity
- Unit of measure

### **Negotiation**

- Initial buyer offer
- Supplier counteroffer(s)
- Buyer counteroffer(s)
- Final negotiated purchase price

### **Outcome**

- Accepted
- Rejected
- Countered
- No Decision

### **Logistics**

- Pickup date
- Pickup location
- Transportation requirements

### **Notes**

- Material quality concerns
- Competitor pricing mentioned
- Supplier concerns
- Follow-up required

---

## **Example**

Conversation:

Buyer: “We can offer $0.82 per pound.”

Supplier: “Can you do $0.85?”

Buyer: “Our best offer is $0.84.”

Supplier: “That works.”

AI extracts:

```text
Opening Offer:
$0.82/lb

Supplier Counter:
$0.85/lb

Final Offer:
$0.84/lb

Outcome:
Accepted
```

The buyer reviews:

✓ Confirm

or

✎ Edit

before the quote is updated.

---

## **Benefits**

- Reduces administrative work.
- Automatically documents negotiations.
- Produces consistent quote histories.
- Improves historical purchasing data.
- Captures information that is often forgotten.
- Creates a valuable dataset for future pricing intelligence.

---

## **Risks**

- Speech-to-text inaccuracies.
- AI may incorrectly identify negotiation outcomes.
- Financial decisions should never be updated automatically without user review.
- Phone recording and transcription laws vary by jurisdiction and may require participant consent.
- Background noise and poor call quality may reduce transcription accuracy.

---

## **Design Principles**

- AI assists the buyer but does not replace buyer judgment.
- AI-generated updates require human confirmation.
- Preserve the original transcript separately from structured quote data.
- Maintain an audit trail of all AI suggestions and user edits.
- Allow buyers to manually edit extracted information before saving.

---

## **Future Opportunities**

Once sufficient negotiation history has been collected, the system could learn:

- Average number of negotiation rounds by supplier.
- Typical supplier counteroffer percentage.
- Average discount from opening offer to final agreement.
- Supplier responsiveness.
- Negotiation success rates.
- Common reasons for rejected quotes.

This information could later improve:

- Dynamic pricing recommendations.
- Acceptance probability predictions.
- Buyer coaching.
- Supplier relationship analytics.

---

## **Decision**

**Recommendation:** Defer to **Version 2**.

Version 1 should establish the quote management workflow and data model first.

Once the underlying quote and negotiation data structures are stable, AI-assisted negotiation capture can automate data entry without requiring changes to the core quote management architecture.