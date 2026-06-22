# Renewal Quote Package

Salesforce metadata package for the Opportunity Renewal Quote feature.

## Contents

| Component | Type | API Name |
|-----------|------|----------|
| Flow | Screen Flow | `RLM_Create_Renewal_Quote_from_Opp` |
| Quick Action | Flow Action | `Opportunity.Renewal_Quote` |
| Lightning Record Page | FlexiPage | `RLM_Opportunity_Record_Page` |

## Flow: RLM Create Renewal Quote from Opp

A Screen Flow launched via the "Renewal Quote" quick action on Opportunity records. It:

1. Retrieves the Opportunity and its OpportunityLineItems
2. Queries renewable Assets on the Account (where `RenewalTerm` is populated)
3. Filters out bundle child assets via AssetRelationship lookup
4. Matches Assets to OpportunityLineItem products (by `Product2Id`)
5. Displays matched assets in a data table for confirmation
6. Calls the `initiateRenewal` action with `renewOutputType = Quote`
7. Updates the created Quote with `OpportunityId` and `QuoteAccountId`

### Prerequisites

- Opportunity must have OpportunityLineItems with `Product2Id`
- Account must have Assets with `RenewalTerm` populated
- Asset `Product2Id` must match at least one OpportunityLineItem `Product2Id`

## Quick Action: Renewal Quote

- **Label:** Renewal Quote
- **Type:** Flow
- **Flow:** `RLM_Create_Renewal_Quote_from_Opp`
- **Object:** Opportunity

## Lightning Record Page: RLM Opportunity Record Page

A standard Opportunity Lightning Record Page with:

- Highlights panel with the Renewal Quote action
- Record Detail (left column, 8-wide)
- Related Lists: OpportunityLineItems, Quotes (right column, 4-wide)
- Activity panel

## Deployment

```bash
# Deploy all components
sf project deploy start \
  --source-dir renewal-quote \
  --target-org <your-org-alias>

# Or deploy individual components
sf project deploy start \
  --source-dir renewal-quote/main/default/flows/RLM_Create_Renewal_Quote_from_Opp.flow-meta.xml \
  --source-dir renewal-quote/main/default/quickActions/Opportunity.Renewal_Quote.quickAction-meta.xml \
  --source-dir renewal-quote/main/default/flexipages/RLM_Opportunity_Record_Page.flexipage-meta.xml \
  --target-org <your-org-alias>
```

### Post-Deployment Steps

1. **Activate the Flow** - Navigate to Setup > Flows > "RLM Create Renewal Quote from Opp" > Activate
2. **Assign the Record Page** - In Lightning App Builder, assign `RLM Opportunity Record Page` as the org default or app-specific page for Opportunity
3. **Verify** - Navigate to an Opportunity record and confirm the "Renewal Quote" action appears in the highlights panel

## Testing

```bash
# Find test opportunities with renewable assets
sf data query \
  --query "SELECT Id, Name FROM Opportunity WHERE AccountId IN (SELECT AccountId FROM Asset WHERE RenewalTerm != NULL) LIMIT 10" \
  --target-org <your-org-alias>
```

1. Navigate to a qualifying Opportunity record
2. Click "Renewal Quote" in the action bar
3. Confirm the asset list is displayed
4. Click Next to create the renewal quote
5. Verify success screen shows a link to the created Quote
