# Build Larkspur Pantry app from order larkspur-order-1

Order larkspur-order-1 (run 01a28850-ad7f-774d-974e-b29b2b3374e1), received 2026-03-08T18:00:00Z.

## Client's words
Customers write to us to skip, pause, cancel, change addresses, swap meals and complain about missing or spoiled items. Build a box desk that handles these tickets end to end in our systems and keeps the kitchen and accounts right. Talk to the team.

## Discovery: 14 questions, 2 document pages
## Rules
- D1: Tell us your allergens in your account; we never pack a meal containing one of them. — Tell us your allergens in your account; we never pack a meal containing one of them. [doc:policy:allergens]
- D2: Missing or damaged items are refunded to your card; contact us within 7 days. — Missing or damaged items are refunded to your card; contact us within 7 days. [doc:policy:changes]
- R1: Merge the second ticket into the first and act once when duplicate complaints are submitted by the same customer for the same missing or spoiled meal within 24 hours. — Customers often complain twice about the same box. Merge the second ticket into the first and act once. [roisin]
- R2: Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. — Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week. [declan]
- R3: Missing items are refunded to the card at the meal's price. — Missing items are refunded to the card at the meal's price. [aoife]
- R4: Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money. — Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money. [aoife]

## Defaults (no quote behind them)
- approval.threshold_cents
- reply

## Unknowns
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
