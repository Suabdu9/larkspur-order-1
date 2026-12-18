# Mold for larkspur-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order larkspur-order-1)

- **D1** Tell us your allergens in your account; we never pack a meal containing one of them.  
  _source: Tell us your allergens in your account; we never pack a meal containing one of them. [doc:policy:allergens]_
- **D2** Missing or damaged items are refunded to your card; contact us within 7 days.  
  _source: Missing or damaged items are refunded to your card; contact us within 7 days. [doc:policy:changes]_
- **R1** Merge the second ticket into the first and act once when duplicate complaints are submitted by the same customer for the same missing or spoiled meal within 24 hours.  
  _source: Customers often complain twice about the same box. Merge the second ticket into the first and act once. [roisin]_
- **R2** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week.  
  _source: Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. [declan]_
- **R3** Missing items are refunded to the card at the meal's price.  
  _source: Missing items are refunded to the card at the meal's price. [aoife]_
- **R4** Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money.  
  _source: Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money. [aoife]_

- **Approval**: above 0 cents (strictly above) in `None` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy_

Defaults (no quote behind them): approval.threshold_cents, reply

Unknowns:
- Exact cut-off time and timezone for address changes if different from packing cutoffs
- Specific conditions or monetary thresholds requiring human escalation for spoiled or missing item complaints
- Exact wording or template for denied refund requests
- Exact financial threshold for automated refund versus manual finance approval
- Specific status required in the ledger when a subscription is paused mid-billing cycle
- Monetary threshold requiring human approval before issuing a refund
- Account status code to be logged when a subscription refund is processed
- Error workflow when payment details are missing during a refund request
- Reconciliation method for partial refunds against original billing invoice
- Report or export needed for weekly accounts reconciliation
- Step to take if a customer receives a duplicate refund for a reported missing item
