# MVP Scope
## **Document Status**

- **Status:** Draft / In Review / Approved
- **Owner:** Kai Beltz 
- **Last Updated:** August 10th, 2026
- **Version:** 01

---

# **1. Product Summary**

## **Product Name**

Quote Management System 

## **One-Sentence Description**

A quote management system that guides scrap metal buyers from initial uncertainty to a finalized, negotiated purchase price.

## **Target User**

**Primary User: 

Scrap Buyer / Purchasing Manager at a small-to-medium metal recycling company (roughly 20-250 employees) who is responsible for buying inbound scrap and negotiating purchase prices. This is the person who: 

- Receives inbound supplier calls
- Negotiates purchase prices
- Decides whether a load is profitable
- Coordinates pickups
- Is measured on margin, throughput, and supplier relationships
- Makes dozens of purchasing decisions every day

In general, these responsibilities can also encompass a variety of other secondary users: 

- Purchasing Managers 
- Operations Managers 
- CFO / Controller 

## **Core Problem**

**Scrap buyers make high-value purchasing decisions every day using fragmented information, manual calculations, and personal experience, making it difficult to consistently protect margins, negotiate effectively, and learn from past purchasing decisions. 

**Problem 1 - Fragmented Information

To price a load, buyers often need information from multiple places:

- Current material prices
- Supplier history
- Transportation estimates
- Previous quotes
- Internal price sheets
- ERP or accounting systems

When that information is scattered across spreadsheets, emails, scale software, or different systems, decision-making slows down and errors become more likely.

**Problem 2 - Margin Protection 

The buyer is constantly balancing two competing objectives between paying enough to win the load while preserving enough margin to remain profitable.

Because scrap prices move frequently, outdated assumptions or inconsistent calculations can quickly erode profitability.

**Problem 3 - Organizational Knowledge Lives in People's Heads 

Experienced buyers develop intuition over years. Certain questions depend on memory rather than accessible company records 

- Is this supplier reliable?
- How much do they usually negotiate?
- Are their loads typically clean?
- Have we bought from them before?

**Problem 4 - Decisions Are Difficult to Learn From**

After a quote closes, companies often know:

- whether they won
- whether they lost

But they don’t systematically capture:

- Why was it won?
- Was it actually profitable?
- Were transportation costs accurate?
- Was contamination higher than expected?
- Was the pricing decision good?

Without structured historical data, improving future purchasing decisions becomes difficult.

## **Core Value Proposition**

**Centralize the scrap purchasing process into a single workflow that helps buyers make consistent purchasing decisions, protect margins, track negotiations, and build a searchable history of every quote and supplier interaction.**

---

# **2. MVP Goal**

The goal of this MVP is to enable scrap buyers to consistently create, calculate, negotiate, track, and close purchase quotes within a single centralized workflow while preserving the data and assumptions behind every purchasing decision. 

**The MVP is successful when:

- A buyer can complete the entire quote lifecycle (from supplier inquiry to finalized purchase) in a single application.
- Every quote records the assumptions, calculations, negotiation history, and final outcome for future reference.
- Buyers can consistently calculate and justify purchase offers using standardized pricing assumptions instead of fragmented spreadsheets and manual calculations.
- Supplier history and quote history are automatically built as a byproduct of normal usage.
- Management has visibility into quote activity, purchasing decisions, and historical performance without relying on disconnected spreadsheets or paper records.

---

# **3. Primary User Scenario**

## **Trigger**

A scrap buyer receives a phone call or inquiry from a supplier looking to sell a load of recyclable material. To determine a fair purchase price, the buyer must quickly gather information from multiple sources which include current material prices, transportation estimates, supplier history, previous quotes, and internal pricing assumptions. Today, much of this information is often spread across spreadsheets, paper records, emails, or multiple software systems, making the purchasing process time-consuming and inconsistent.

The buyer opens the application to centralize this information, calculate a recommended purchase price, and manage the quote through negotiation and completion.

## **Desired Outcome**

The buyer wants to confidently determine a profitable purchase price, negotiate with the supplier, and record the final transaction without switching between multiple spreadsheets or systems.

For the business, the desired outcome is a standardized purchasing workflow that reduces administrative effort, preserves historical purchasing knowledge, protects profit margins, and provides management with visibility into purchasing performance.

## **Basic Workflow**

1. A supplier contacts the buyer with a load of recyclable material.
2. The buyer creates a new quote and selects the supplier and material.
3. The system gathers the relevant pricing assumptions and calculates a recommended purchase price.
4. The buyer negotiates with the supplier and records the outcome.
5. The completed transaction is saved, and supplier history, quote history, and purchasing metrics are automatically updated.

---

# **4. In Scope**

The MVP will include the following capabilities.

## **Quote Management**

The application will provide a centralized workflow for creating, managing, negotiating, and closing purchase quotes. 

**Capabilities:**

- Create, edit, and save purchase quotes.
- Track quote status (Draft, Submitted, Accepted, Rejected, Countered, Closed).
- Record quote revisions throughout the negotiation process.
- Store all historical quote information for future reference.

## **Supplier Management**

The application will maintain a centralized database of suppliers and automatically build supplier history over time. 

**Capabilities:**

- Create and manage supplier profiles.
- Store supplier contact and location information.
- Track historical quotes and transactions for each supplier.
- Automatically generate supplier statistics (acceptance rate, previous purchases, average purchase price, etc.).

## **Material & Pricing Management**

The application will manage company-defined material categories and pricing assumptions used during quote calculations.

**Capabilities**

- Configure recyclable material types.
- Maintain an internal material price sheet. (See Hybrid Material Pricing Engine References Here: [[Product Iterations & Ideas Backlog]])
- Store default processing costs, quality allowances, and target margins for each material.
- Allow buyers to override pricing assumptions when appropriate.

## **Purchase Recommendation Engine***

The application will assist buyers in determining a profitable purchase price using deterministic business rules. 

**Capabilities: 

- Estimate transportation costs.
- Calculate maximum purchase price.
- Generate recommended opening and target offers.
- Display expected gross profit and expected margin.
- Warn buyers when proposed offers exceed company pricing guidelines.

## **Quote Outcome Tracking**

The application will record the results of every purchasing decision and compare expected outcomes with actual performance.

**Capabilities: 

- Record accepted, rejected, countered, and expired quotes.
- Record actual delivery information.
- Record actual resale information.
- Compare estimated and realized profitability.
- Preserve historical assumptions used during quote creation.

## **Dashboard & Reporting**

The application will provide visibility into purchasing activity for buyers and management.

**Capabilities:

- Display active and completed quotes.
- View quote pipeline by status.
- View supplier performance and purchasing history.
- Track purchasing activity and historical quote outcomes.


---

# **5. Out of Scope**

The MVP will not include:

- AI-generated pricing recommendations
- Commodity price forecasting
- Supplier acceptance prediction
- Inventory optimization
- ERP integrations
- Automated negotiation
- Marketplace functionality

These items may be considered for later versions.

---

# **6. Primary User**

## **Role**

**Primary User:** Scrap Buyer / Purchasing Agent 

The primary user is responsible for evaluating incoming scrap offers, negotiating purchase prices, and ensuring purchased material can be resold profitably while meeting the company's margin objectives. 
## **Responsibilities**

- Receiving supplier inquiries and purchase opportunities.
- Determining an appropriate purchase price for incoming material.
- Negotiating purchase offers with suppliers.
- Coordinating transportation or pickup requirements.
- Recording purchasing decisions and quote outcomes.
- Maintaining profitable purchasing decisions while remaining competitive.
- Building and maintaining relationships with suppliers.

## **Current Workflow**

Today, the buyer typically performs the following workflow: 

1. A supplier contacts the buyer with material available for sale.
2. The buyer gathers information about the material, quantity, location, and pickup requirements.
3. The buyer references multiple sources of information, such as spreadsheets, price sheets, emails, previous quotes, ERP systems, and personal experience.
4. The buyer estimates transportation costs, resale value, and expected profitability.
5. The buyer negotiates a purchase price with the supplier.
6. The buyer records the outcome using existing company processes, which may include spreadsheets, paper forms, accounting software, or ERP systems.
7. Historical information is referenced manually during future negotiations.

---

# **7. Functional Requirements**

## **Quote Management**

The system must:

- Allow buyers to create a new purchase quote.
- Allow buyers to edit draft quotes.
- Assign each quote a unique identifier.
- Track the quote lifecycle using predefined statuses.
- Record every negotiation revision.
- Preserve all historical quote revisions.
- Prevent completed quotes from being edited without authorization.
- Store the assumptions used when the quote was calculated.

## **Supplier Management**

The system must:

- Allow users to create supplier profiles.
- Allow users to edit supplier information.
- Store supplier contact information.
- Store supplier locations.
- Associate every quote with exactly one supplier.
- Automatically calculate supplier statistics.
- Display previous quote history for each supplier.

## **Material & Pricing Management**

The system must:

- Allow administrators to configure recyclable material types.
- Support multiple pricing methods for each material.
- Maintain an internal material price sheet.
- Support benchmark-based pricing calculations.
- Allow managers to override benchmark prices.
- Store default processing costs.
- Store default quality allowances.
- Store target margins.
- Preserve pricing assumptions used for historical quotes.


## Purchase Recommendation Engine

The system must: 

- Estimate transportation costs.
- Calculate expected resale value.
- Calculate maximum purchase price.
- Generate a recommended opening offer.
- Generate a recommended negotiation target.
- Display expected gross profit.
- Display expected gross margin.
- Warn buyers when the proposed purchase price exceeds configured pricing rules.
- Allow authorized users to override recommendations.

## Quote Outcome Tracking 

The system must: 

- Record accepted quotes.
- Record rejected quotes.
- Record counteroffers.
- Record expired quotes.
- Record actual delivery information.
- Record actual resale information.
- Compare estimated and realized profitability.
- Preserve historical pricing assumptions.
- Automatically update supplier history after quote completion.

See AI Assisted Negotiation Capture in [[Product Iterations & Ideas Backlog]] for a planned implementation for version 2. 

## Dashboard & Reporting 

The system must: 

- Display all active quotes.
- Display completed quotes.
- Filter quotes by status.
- Display supplier history.
- Display quote history.
- Display purchasing metrics.
- Display historical purchasing performance.


---

# **8. Business Rules**

**Quote Rules: 

- A quote belongs to exactly one supplier.
- A quote must contain at least one material.
- Every quote must have a unique identifier.
- A quote must always have a status (Draft, Submitted, Countered, Accepted, Rejected, Expired, Closed).
- Only valid status transitions are allowed (e.g a "closed" quote cannot be later submitted").
- Every negotiation revision must be preserved.
- Closed quotes cannot be edited.
- Accepted quotes require a final negotiated purchase price.
- A **Draft** quote that has never been submitted may be permanently deleted.
- A **Submitted, Countered, Accepted, Rejected, Expired, or Closed** quote should generally not be permanently deleted, because it represents a real business event.
- If one of those quotes was created by mistake, it should be marked **Voided** rather than deleted.
- Voiding a quote should require a reason and preserve the original record for audit/history purposes.

**Supplier Rules: 

- A supplier may have many quotes. 
- Deleting a supplier must not delete historical quotes. 
- Supplier statistics are derivied from completed quotes. 
- Supplier history cannot be manually edited. 
- A supplier with no associated quotes or transactions may be permanently deleted by an authorized user.
- A supplier with historical quotes or transactions cannot be permanently deleted.
- A supplier with historical activity may instead be marked **Inactive** or **Archived**.
- Archived suppliers remain visible in historical records but cannot be selected for new quotes unless reactivated.

**Pricing Rules: 

- Every material must have exactly one default pricing strategy: Fixed Price or Benchmark Formula. Users may override the price produced by a material’s default pricing strategy when authorized, but the system must preserve the original calculated price, overridden price, and reason for the override.

- Every quote stores a snapshot of all pricing inputs and calculation results used to generate the purchase recommendation.

- When a quote is created, the system must preserve a snapshot of all material pricing parameters used in the calculation. Subsequent changes to the material configuration must not modify historical quotes or their calculated recommendations.

- Every manual override of a system-generated pricing recommendation must record an override reason. The system should support standardized reason categories and optional explanatory notes.

- The system recommendation should always be preserved even if overridden.

**Recommendation Rules: 

- Every purchase recommendation must include a transportation cost estimate. Every transportation estimate must be calculated using the supplier location, destination yard, estimated shipment weight, and the company's configured transportation cost parameters. The system must preserve and display the inputs used to calculate each transportation estimate, including the supplier location, destination yard, estimated shipment weight, transportation rate, and any additional cost adjustments.

- The recommendation engine must calculate the maximum purchase price that satisfies the company’s configured profitability requirements based on the expected resale value and estimated costs.

- The recommendation engine must calculate an expected gross margin based on the difference between estimated resale value and estimated costs. 

- The recommendation engine must evaluate every proposed purchase against the workspace's configured purchasing policy and notify the buyer whenever one or more policy thresholds are exceeded.

**Outcome Rules: 

- Every completed quote records an outcome.

- Actual profitability is calculated after resale.

- Estimated profitability is never overwritten.

- All non-voided quotes contribute to supplier quote-history statistics. Accepted and rejected quotes contribute to negotiation and acceptance statistics. Closed transactions contribute to realized purchasing, volume, and profitability statistics.

**Workspace & User Management 

- Every workspace must have at least one user. 

- Every user within a workspace must be assigned exactly one role, either Admin or Contributor. 

- Every workspace must have a name and at least one Admin. 

- Contributors may create, edit, and manage suppliers, quotes, materials, and other workspace data.

- The purchasing policy must define the default target margin and minimum acceptable margin.

- The workspace must define the transportation cost parameters used by the transportation estimator.

- Changes to workspace purchasing policies apply only to future calculations and must not alter historical quotes.

- The system must record when a workspace policy is changed, who changed it, and the previous and new values.

- Only Admins may modify workspace-level purchasing policies.

- Only Admins may invite or remove users from a workspace. 

- Only Admins may delete a workspace. Deleting a workspace permanently removes all associated data. 

- A workspace must always contain at least one Admin. The last remaining Admin cannot remove themselves or be removed until another Admin has been assigned. 

---

# **9. Data Required**

The MVP must store or process the following core data entities.

---
## **Workspace**

Represents the shared company environment containing users, suppliers, materials, purchasing policies, and quotes.

### **Created By**

- Workspace Admin

### **Viewable By**

- Admins
- Contributors assigned to the workspace

### **Editable By**

- Admins

### **Becomes Immutable**

The workspace itself does not become immutable, but historical configuration changes must be preserved.

### **Historical Values Preserved**

Yes.

The system should preserve changes to:

- Purchasing policies
- Transportation parameters
- Workspace configuration
- User role assignments

Changes must not retroactively alter historical quotes.

---

## **Workspace User / Membership**

Represents a user’s membership and role within a workspace.

### **Required Data**

- User ID
- Workspace ID
- Role
- Date Added
- Added By
- Status

Supported roles:

- Admin
- Contributor

### **Created By**

- Admin

### **Viewable By**

- Workspace users

### **Editable By**

- Admins

### **Becomes Immutable**

Historical membership records should not be overwritten after removal.

### **Historical Values Preserved**

Yes.

The system should preserve:

- Previous role
- Role changes
- Date added
- Date removed
- Admin responsible for changes

---

## **Purchasing Policy**

Represents the workspace-level rules used by the recommendation engine.

### **Required Data**

- Target Margin
- Minimum Acceptable Margin
- Transportation Cost Parameters
- Maximum Manual Override Threshold
- Manager Approval Threshold, if enabled
- Default Currency
- Default Weight Unit

### **Created By**

- Workspace Admin during setup

### **Viewable By**

- Admins
- Contributors

### **Editable By**

- Admins

### **Becomes Immutable**

The current policy remains editable.

However, once a quote uses a policy value, that value must be preserved within the quote snapshot.

### **Historical Values Preserved**

Yes.

Policy changes must not change historical quote calculations.

---

## **Supplier**

Represents a company or individual offering recyclable material for sale.

### **Required Data**

- Supplier ID
- Workspace ID
- Supplier Name
- Contact Name
- Phone
- Email
- Pickup Address
- Status
- Notes

### **Created By**

- Admin
- Contributor

### **Viewable By**

- Workspace users

### **Editable By**

- Admin
- Contributor

### **Becomes Immutable**

Supplier profile information remains editable.

However, supplier records with historical business activity should not be permanently deleted.

### **Historical Values Preserved**

Partially.

Historical quotes must preserve the supplier relationship even if the supplier’s contact information later changes.

Suppliers with historical activity may be archived rather than deleted.

---

## **Material**

Represents a company-defined recyclable material category.

### **Required Data**

- Material Template ID
- Material Name
- Material Category
- Material Grade / Subtype, if applicable
- Default Benchmark Association, if applicable
- Suggested Pricing Strategy
- Suggested Material Multiplier, if applicable
- Suggested Fixed Pricing Adjustment, if applicable
- Active / Inactive Status

### **Created By**

- Application administrators / system configuration 

### **Viewable By**

- All workspaces

### **Editable By**

- Application administrators only 

### **Becomes Immutable**

- System templates may be updated over time, but changes must not alter existing workspace material configurations or historical quotes.

### **Historical Values Preserved**

Yes, where necessary for traceability.

Existing workspace materials should preserve the template values that were copied when they were created.

---

## **Material Benchmark Price**

Represents the current reference price used by benchmark-based pricing strategies.

### **Required Data**

- Benchmark ID
- Material ID
- Material / Commodity Reference
- Price
- Unit
- Source
- Timestamp
- Manual or External Source Indicator

### **Created By**

Either:

- Admin manually
- External integration automatically

### **Viewable By**

- Workspace users

### **Editable By**

Manual benchmark entries may be updated by authorized users.

Externally sourced observations should not be manually modified.

### **Becomes Immutable**

Historical benchmark observations should become immutable once recorded.

### **Historical Values Preserved**

Yes.

A quote must preserve the exact benchmark value used during its calculation.

---

## **Quote**

Represents a proposed purchase transaction with a supplier.

### **Required Data**

#### **General Information**

- Quote ID
- Workspace ID
- Supplier ID
- Buyer ID
- Yard / Facility
- Created At
- Updated At
- Expiration Date
- Current Status

#### **Material Information**

- Material
- Estimated Weight
- Weight Unit
- Pickup or Delivery
- Notes

#### **Pricing Information**

- Proposed Purchase Price
- Recommended Opening Offer
- Recommended Target Offer
- Maximum Purchase Price
- Final Negotiated Purchase Price, if applicable

### **Created By**

- Admin
- Contributor

### **Viewable By**

- Workspace users

### **Editable By**

Draft quotes:

- Admin
- Contributor

Submitted or active negotiation quotes:

- According to quote workflow rules

Closed or voided quotes:

- Not editable through normal workflow

### **Becomes Immutable**

Historical pricing and negotiation information becomes immutable as it is recorded.

Closed quotes become immutable except through authorized administrative correction procedures.

### **Historical Values Preserved**

Yes.

Quotes are core historical transaction records.

---

## **Quote Pricing Snapshot**

Represents every pricing input and calculation result used when the quote recommendation was generated.

### **Required Data**

#### **Pricing Inputs**

- Pricing Strategy
- Benchmark Price
- Material Multiplier
- Material Adjustment
- Quality Adjustment
- Processing Cost
- Transportation Estimate
- Target Margin
- Risk Adjustment, if used

#### **Calculation Results**

- Estimated Resale Price
- Recommended Opening Offer
- Recommended Target Offer
- Maximum Purchase Price
- Expected Gross Profit
- Expected Margin

#### **Human Overrides**

- Override Indicator
- Override Value
- Override Reason
- User Responsible
- Timestamp

### **Created By**

- System when the recommendation is generated

### **Viewable By**

- Workspace users

### **Editable By**

The original snapshot should not be editable.

New calculations should create a new snapshot or revision rather than overwrite the previous one.

### **Becomes Immutable**

Immediately after it is used to create or submit a quote recommendation.

### **Historical Values Preserved**

Yes.

This record exists specifically to preserve historical calculation context.

---

## **Transportation Estimate**

Represents the transportation cost calculation used for a quote.

### **Required Data**

- Supplier Location
- Destination Yard
- Estimated Shipment Weight
- Distance
- Transportation Rate
- Truck Capacity, if used
- Estimated Number of Trips
- Additional Cost Adjustments
- Estimated Total Transportation Cost
- Estimated Transportation Cost per Unit

### **Created By**

- System

### **Viewable By**

- Workspace users

### **Editable By**

The system-generated estimate should be preserved.

Authorized users may provide a manual override.

### **Becomes Immutable**

Once attached to a submitted quote, the estimate used for that quote must be preserved.

### **Historical Values Preserved**

Yes.

The system must preserve:

- Original estimate
- Override, if any
- Override reason
- Inputs used in the calculation

---

## **Quote Revision / Negotiation Event**

Represents each material change during negotiation.

### **Required Data**

- Quote ID
- Revision / Event ID
- Event Type
- Buyer or Supplier
- Proposed Price
- Timestamp
- User Responsible
- Notes
- Source

Possible event types include:

- Initial Offer
- Supplier Counteroffer
- Buyer Counteroffer
- Accepted
- Rejected
- Expired
- Voided

### **Created By**

Either:

- User manually
- Future AI-assisted negotiation capture

### **Viewable By**

- Workspace users

### **Editable By**

Historical events should not normally be edited.

Corrections should be handled through an explicit correction or void mechanism.

### **Becomes Immutable**

Once recorded as part of the negotiation history.

### **Historical Values Preserved**

Yes.

Negotiation history must remain auditable.

---

## **Delivery Result**

Represents what actually happened when purchased material arrived.

### **Required Data**

- Quote ID
- Actual Delivered Weight
- Delivery Date
- Actual Transportation Cost
- Actual Processing Cost
- Material Quality Observations
- Actual Usable Weight, if tracked

### **Created By**

- Authorized workspace user

### **Viewable By**

- Workspace users

### **Editable By**

Authorized users until the transaction is closed.

### **Becomes Immutable**

When the transaction is closed.

### **Historical Values Preserved**

Yes.

Delivery data contributes to supplier performance statistics and profitability analysis.

---

## **Resale / Transaction Outcome**

Represents the final economic outcome of an accepted purchase.

### **Required Data**

- Quote ID
- Actual Resale Price
- Actual Resale Quantity
- Actual Revenue
- Actual Costs
- Realized Profit
- Realized Margin
- Profit Variance
- Close Date

### **Created By**

- Authorized workspace user

### **Viewable By**

- Workspace users

### **Editable By**

Authorized users until the quote is closed.

### **Becomes Immutable**

When the quote is closed.

### **Historical Values Preserved**

Yes.

This record is required for historical profitability analysis.

---

## **Supplier Statistics**

Represents derived metrics calculated from supplier quote and transaction history.

### **Example Metrics**

- Total Quotes
- Accepted Quotes
- Rejected Quotes
- Acceptance Rate
- Total Purchased Weight
- Average Final Purchase Price
- Average Realized Margin
- Average Weight Variance
- Last Transaction Date
- Total Purchase Volume

### **Created By**

- System

### **Viewable By**

- Workspace users

### **Editable By**

Not directly editable.

Statistics are derived from underlying records.

### **Becomes Immutable**

Not applicable.

Statistics may change whenever new historical records are added.

### **Historical Values Preserved**

The underlying transactions must be preserved.

The derived statistic itself does not necessarily need to be permanently stored in Version 1.

---

# **10. External Integrations**

## **Required for MVP**

### **Metal / Commodity Pricing Data Provider**

**Purpose:**

Provide current and historical benchmark metal prices used by the Hybrid Material Pricing Engine.

The integration should provide benchmark/reference pricing for supported commodities such as:

- Aluminum
- Copper
- Zinc
- Nickel
- Other supported metals as required

The external benchmark does not represent the final expected resale price of a specific scrap material.

Instead, the benchmark acts as an input into the workspace’s configured pricing strategy.

Example:

Benchmark Price  
↓  
Material Multiplier  
↓  
Material-Specific Adjustments  
↓  
Estimated Resale Price

The system must record:

- Price
- Commodity / benchmark
- Unit
- Source
- Timestamp
- Date retrieved

The exact benchmark used to generate a quote recommendation must be preserved in the Quote Pricing Snapshot.

The system should also allow an authorized user to manually provide a price when an appropriate external benchmark is unavailable.

### **Mapping / Routing Provider**

**Purpose:**

Calculate transportation distance between the supplier pickup location and the destination recycling facility.

The routing integration should provide:

- Origin
- Destination
- Driving distance
- Estimated travel duration

The Transportation Engine will combine the route information with workspace-configured transportation parameters.

Example:

Supplier Address  
↓  
Routing API  
↓  
135-mile driving distance  
↓  
Workspace Transportation Rate  
↓  
Additional Transportation Costs  
↓  
Estimated Transportation Cost

The routing provider is responsible for determining route information.

The application remains responsible for calculating the actual transportation cost estimate.

### **Authentication Provider**

**Purpose:**

Handle:

- User registration
- Login
- Password recovery
- Session management
- Identity verification

Application-level workspace permissions remain controlled by the application.

For example, the authentication provider determines:

“This user is Kai.”

The application determines:

“Kai is an Admin in Workspace A and therefore may modify its purchasing policy.”

## **Optional for MVP**

### **Address Validation / Geocoding**

**Purpose:**

Convert supplier addresses into standardized geographic locations and reduce errors when calculating transportation distance.

This may be provided by the same mapping provider used for routing.

## **Deferred**

### **Phone / Voice Integration**

**Purpose:**

Capture authorized supplier negotiation calls for AI-assisted negotiation tracking.

**Reason Deferred:**

Manual negotiation tracking should be established before introducing automated call capture.

A future version may support:

Phone Call  
↓  
Audio Capture  
↓  
Transcription  
↓  
AI Negotiation Extraction  
↓  
Buyer Confirmation  
↓  
Quote Revision History

### **Freight / Carrier Pricing Integration**

**Purpose:**

Replace or supplement workspace-defined transportation rates with actual carrier quotes or market freight rates.

**Reason Deferred:**

The MVP should validate the quote and purchasing workflow before integrating with external enterprise systems.

### **Market Forecasting Data**

**Purpose:**

Provide additional market information for future predictive pricing models.

Potential inputs may include:

- Historical metal prices
- Futures prices
- Market volatility
- Macroeconomic indicators
- Manufacturing activity

**Reason Deferred:**

 Version 1 should use deterministic and explainable pricing rules before introducing predictive forecasting models.
---

# **11. Roles and Permissions**

Every user must belong to a workspace and must have exactly one role within that workspace:

- **Admin**
- **Contributor**

Both roles may participate in the normal scrap purchasing and quote management workflow. Administrative privileges are reserved for actions that affect workspace configuration, membership, or company-wide purchasing policies.

---

## **Admin**

Admins are responsible for managing both purchasing activity and workspace-level configuration.

### **Can:**

- Create, view, and edit suppliers.
- Archive suppliers according to supplier deletion and archival rules.
- Create, edit, submit, negotiate, and close purchase quotes.
- Void quotes when permitted by quote business rules.
- View all historical quotes and supplier activity within the workspace.
- Record delivery and resale outcomes.
- View dashboards, supplier statistics, and purchasing reports.
- Use and override system-generated pricing recommendations.
- Provide required reasons for pricing overrides.
- Configure workspace materials.
- Add materials from the System Material Library.
- Create custom workspace materials.
- Edit material pricing strategies and cost assumptions.
- Configure workspace purchasing policies.
- Configure target and minimum margins.
- Configure transportation cost parameters.
- Configure pricing warning and override thresholds.
- Configure workspace yards / facilities.
- Invite Contributors and other Admins to the workspace.
- Change user roles.
- Remove users from the workspace.
- Delete the workspace according to workspace deletion rules.

### **Cannot:**

- Modify historical pricing snapshots attached to finalized quotes.
- Alter historical negotiation events through the normal workflow.
- Retroactively change historical quote calculations by editing current workspace or material settings.
- Permanently delete historical transactional records that must be preserved under the system’s data-retention rules.
- Remove the final remaining Admin from a workspace without first assigning another Admin.

---

## **Contributor**

Contributors are responsible for carrying out the normal purchasing and quote-management workflow using policies configured by workspace Admins.

### **Can:**

- Create, view, and edit suppliers.
- Create purchase quotes.
- Edit draft quotes.
- Submit purchase quotes.
- Record buyer offers and supplier counteroffers.
- Accept or reject quote outcomes according to the quote workflow.
- Record negotiation notes.
- Record delivery information.
- Record resale outcomes.
- Close eligible quotes.
- View quote history.
- View supplier history and statistics.
- View active workspace materials and their pricing assumptions.
- View workspace purchasing policies.
- Generate system pricing recommendations.
- Override system-generated recommendations when workspace policy permits.
- Record required override reasons.
- View transportation calculations and recommendation explanations.
- View workspace dashboards and purchasing reports.

### **Cannot:**

- Invite users to the workspace.
- Remove users from the workspace.
- Change another user’s role.
- Delete the workspace.
- Modify workspace-level purchasing policies.
- Modify company-wide transportation parameters.
- Modify pricing warning or approval thresholds.
- Create or modify workspace material configurations unless specifically granted that permission in a future version.
- Modify historical pricing snapshots.
- Modify finalized negotiation events through the normal workflow.
- Permanently delete protected historical transactional records.
