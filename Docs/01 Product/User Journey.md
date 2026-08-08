# User Journey - Quote Management (Version 1)

> **Goal:** Help scrap buyers consistently determine a profitable purchase price while creating a historical database of purchasing decisions.

---

# Primary User

**Role:** Scrap Buyer / Purchasing Manager

**Primary Goal:**

> "A supplier just called. What should I pay for this load?"

---

# Success Criteria

The buyer should be able to:

- Generate a recommended purchase price in under 2 minutes
- Protect company margins
- Record every quote
- Track negotiation outcomes
- Build supplier history automatically

---

# User Journey

## Step 1: Supplier Calls

A supplier contacts the buyer with a load they want to sell.

Example:

> "Hi, we have approximately 20,000 pounds of aluminum extrusion available for pickup."

---

## Step 2: Open Quote Management

The buyer opens the Quote Management dashboard and selects:

> **New Quote**

---

## Step 3: Select Supplier

The buyer searches for the supplier.

### Existing Supplier

The software automatically loads:

- Company information
- Address
- Previous quotes
- Previous purchases
- Historical notes

### New Supplier

The buyer enters:

- Company name
- Contact
- Phone number
- Pickup address

The supplier is automatically saved for future quotes.

---

## Step 4: Select Material

The buyer chooses the material.

Example:

- Aluminum Extrusion
- Copper #1
- Copper #2
- Stainless Steel
- Brass
- Prepared Steel

Each material contains default assumptions such as:

- Processing cost
- Quality allowance
- Required target margin

These defaults can be overridden.

---

## Step 5: Enter Load Details

The buyer enters:

- Estimated weight
- Pickup or delivery
- Pickup address
- Special notes

Example:

```text
Material:
Aluminum Extrusion

Estimated Weight:
20,000 lbs

Pickup Required:
Yes
```

---

## Step 6: Automatic Transportation Estimate

The software automatically:

- Calculates driving distance
- Estimates drive time
- Estimates transportation cost

Inputs:

- Supplier address
- Company yard
- Company transportation assumptions

Output:

```text
Estimated Transportation Cost

$425

Transportation Cost per Pound

$0.021/lb
```

The buyer may override the estimate.

---

## Step 7: Retrieve Current Material Price

The software retrieves the company's current resale estimate.

Example:

```text
Today's Internal Price Sheet

Aluminum Extrusion

$0.98/lb
```

This value comes from:

- Internal price sheet (Version 1)
- ERP integration (future)
- Commodity integrations (future)

The buyer may override the value if necessary.

---

## Step 8: Review Cost Assumptions

The buyer reviews:

- Expected resale value
- Transportation cost
- Processing cost
- Quality allowance
- Target margin

Example:

```text
Expected Resale Price:
$0.98/lb

Transportation:
$0.021/lb

Processing:
$0.045/lb

Quality Allowance:
$0.015/lb

Required Margin:
$0.060/lb
```

---

## Step 9: Generate Recommendation

The buyer selects:

> **Calculate Quote**

The software calculates:

- Maximum purchase price
- Suggested opening offer
- Suggested negotiation range
- Expected profit
- Expected gross margin

Example:

```text
Opening Offer

$0.80/lb

Recommended Target

$0.82/lb

Maximum Purchase Price

$0.84/lb

Expected Gross Profit

$1,560
```

---

## Step 10: Review Recommendation

The buyer can:

- Accept recommendation
- Increase offer
- Decrease offer

If the buyer exceeds the recommended maximum, the software displays a warning.

Example:

> Warning: Expected margin falls below company minimum.

---

## Step 11: Submit Quote

The buyer submits the quote.

The quote status becomes:

- Draft
- Submitted
- Awaiting Response

The quote is stored in the database.

---

## Step 12: Supplier Responds

The buyer records one of four outcomes:

### Accepted

Record:

- Final negotiated price
- Expected pickup date

---

### Countered

Record:

- Supplier counter offer

The software recalculates:

- Expected margin
- Updated recommendation

---

### Rejected

Record reason:

- Price
- Competitor
- Timing
- Sold elsewhere
- Unknown

---

### Expired

The quote closes automatically.

---

## Step 13: Record Delivery

After pickup, the buyer records:

- Actual delivered weight
- Actual transportation cost
- Processing cost
- Quality observations

This information is used for reporting.

---

## Step 14: Record Final Sale

After the material is sold, the buyer records:

- Actual resale price
- Actual revenue

The software calculates:

- Estimated profit
- Actual profit
- Margin variance

Example:

```text
Estimated Profit

$1,560

Actual Profit

$1,420

Difference

-$140
```

---

## Step 15: Close Quote

The quote status becomes:

> Closed

---

## Step 16: Supplier History Updates Automatically

The software updates supplier statistics.

Example:

- Total Quotes
- Accepted Quotes
- Acceptance Rate
- Average Purchase Price
- Average Margin
- Average Weight
- Last Transaction

No manual work is required.

---

# Dashboard Benefits

After months of usage, management can answer questions like:

- Which buyers generate the highest margins?
- Which suppliers consistently negotiate?
- Which materials are becoming less profitable?
- Where are transportation costs increasing?
- Which quotes lose money?
- Which suppliers are most valuable?

---

# Future AI Enhancements

Version 2+

- AI extracts information from phone call notes
- Acceptance probability prediction
- Supplier risk scoring
- Dynamic pricing recommendations
- Commodity forecasting
- Inventory optimization
- Automatic negotiation insights

---

# Summary Workflow

```text
Supplier Calls
        │
        ▼
Create Quote
        │
        ▼
Select Supplier
        │
        ▼
Select Material
        │
        ▼
Enter Load Details
        │
        ▼
Estimate Transportation
        │
        ▼
Retrieve Material Price
        │
        ▼
Generate Recommendation
        │
        ▼
Submit Quote
        │
        ▼
Supplier Responds
        │
        ▼
Record Delivery
        │
        ▼
Record Final Sale
        │
        ▼
Close Quote
        │
        ▼
Supplier History Updates
```