# Mold for larkspur-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order larkspur-order-1)

- **D1** Tuesday boxes close Sunday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00"_
- **D2** Thursday boxes close Tuesday 18:00 Irish time.  
  _source: declan: "Thursday boxes close Tuesday 18:00"_
- **D3** Saturday boxes close Thursday 18:00 Irish time.  
  _source: declan: "Saturday boxes close Thursday 18:00"_
- **D4** A change after the cutoff applies to the following week.  
  _source: declan: "A change after the cutoff applies to the following week."_
- **D5** The 'Changing your box' page saying 48 hours is out of date.  
  _source: declan: "The 'Changing your box' page saying 48 hours is out of date."_
- **D6** Missing items are refunded to the card at the meal's price.  
  _source: aoife: "Missing items are refunded to the card at the meal's price."_
- **D7** Spoiled items get store credit for the meal, and only with a photo.  
  _source: aoife: "Spoiled items get store credit for the meal, and only with a photo"_
- **D8** If a spoiled item complaint has no photo, ask for one and move no money.  
  _source: aoife: "without a photo ask for one and move no money."_
- **D9** Contact for missing or damaged items must be within 7 days.  
  _source: doc:policy:changes: "Missing or damaged items are refunded to your card; contact us within 7 days."_
- **D10** Never pack a meal containing an allergen declared in the account.  
  _source: doc:policy:allergens: "we never pack a meal containing one of them."_
- **D11** Never swap a meal into one that contains an allergen the subscription declares.  
  _source: declan: "Never swap a meal into one that contains an allergen the subscription declares."_
- **D12** If the only swap would contain an allergen, refuse the swap and tell the customer.  
  _source: declan: "If the only swap would, refuse the swap and tell the customer."_
- **D13** Every Monday 09:00 Irish time file last week's packing report with kitchen_file_packing_report: skips, pauses and swaps per delivery day.  
  _source: declan: "Every Monday 09:00 Irish time file last week's packing report with kitchen_file_packing_report: skips, pauses and swaps per delivery day."_

- **Approval**: above 30000 cents (at or above) in `accounts`  
  _source: aoife: "Refunds of €300.00 or more need my approval in #accounts before money moves."_
- **typical_missing_meal_cost_cents** = 1200 cents — _aoife: "Most refunds are a single missing meal, about twelve euro."_

Unknowns:
- Specific procedure for processing a 'cancel' request (cutoff vs immediate).
- Specific procedure for processing an 'address change' (cutoff vs immediate).
- Whether 'office customers' managed by Tomás have different rules.

## Version 2.0.0 — effective from 2026-03-10T13:00:00Z (order larkspur-change-1)

- **D1** Tell us your allergens in your account; we never pack a meal containing one of them.  
  _source: Tell us your allergens in your account; we never pack a meal containing one of them. [doc:policy:allergens]_
- **D2** Missing or damaged items are refunded to your card; contact us within 7 days.  
  _source: Missing or damaged items are refunded to your card; contact us within 7 days. [doc:policy:changes]_
- **R1** Merge the second ticket into the first and act once when duplicate complaints are submitted by the same customer for the same missing or spoiled meal within 24 hours.  
  _source: Customers often complain twice about the same box. Merge the second ticket into the first and act once. [roisin]_
- **R2** Each delivery day has a packing cutoff in Irish time: Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 12:00, Saturday boxes Thursday 18:00. A change after the cutoff applies to the following week.  
  _source: Thursday's packing cutoff moves to Tuesday 12:00. (change order)_
- **R3** Missing items are refunded to the card at the meal's price.  
  _source: Missing items are refunded to the card at the meal's price. [aoife]_
- **R4** Spoiled items with a photo are refunded to the card, and without a photo ask for one and move no money.  
  _source: spoiled items with a photo are refunded to the card instead of credited. (change order)_

- **Approval**: above 2000 cents (strictly above) in `accounts`  
  _source: change order: Two changes from now: refunds for missing items over €20 need Aoife's approval in #accounts (no approval was needed below €300 before), and spoiled items with a_

Defaults (no quote behind them): change: approval limit: model said 2000, change text says 30000; enforcing 2000

Unknowns:
- Exact cut-off time and timezone for address changes if different from packing cutoffs
- Specific conditions or monetary thresholds requiring human escalation for spoiled or missing item complaints
- Exact wording or template for denied refund requests
- Specific status required in the ledger when a subscription is paused mid-billing cycle
- Account status code to be logged when a subscription refund is processed
- Error workflow when payment details are missing during a refund request
- Reconciliation method for partial refunds against original billing invoice
- Report or export needed for weekly accounts reconciliation
- Step to take if a customer receives a duplicate refund for a reported missing item
