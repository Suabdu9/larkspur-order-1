# Mold for larkspur-order-1

## Version 1.0.0 — effective from 1970-01-01T00:00:00Z (order larkspur-order-1)

- **D1** Tuesday boxes close Sunday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."_
- **D2** Thursday boxes close Tuesday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."_
- **D3** Saturday boxes close Thursday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."_
- **D4** A change after the cutoff applies to the following week.  
  _source: declan: "A change after the cutoff applies to the following week."_
- **D5** Missing or damaged items must be reported within 7 days.  
  _source: doc:policy:changes: "Missing or damaged items are refunded to your card; contact us within 7 days."_
- **D6** Missing items are refunded to the card at the meal's price.  
  _source: aoife: "Missing items are refunded to the card at the meal's price."_
- **D7** Spoiled items get store credit for the meal, and only with a photo.  
  _source: aoife: "Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money."_
- **D8** Never pack a meal containing an allergen declared in the account.  
  _source: doc:policy:allergens: "Tell us your allergens in your account; we never pack a meal containing one of them."_
- **D9** Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer.  
  _source: declan: "Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer."_
- **D10** Office customers (customer ids starting office-) require approval in #office-orders for any refund or change.  
  _source: tomas: "Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first."_

- **Approval**: above 0 cents (strictly above) in `office-orders` **[default]** no approval limit was stated; until one is, every money movement asks for approval rather than risk one that breaks policy  
  _source: tomas: "Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first."_
- **meal_price_estimate** = 1200 cents — _aoife: "Most refunds are a single missing meal, about twelve euro."_

Defaults (no quote behind them): approval.threshold_cents

Unknowns:
- Specific status name for tickets waiting on refund settlement webhooks
- Maximum refund amount for automatic processing for non-office customers
- Specific sign-off for customer replies

## Version 2.0.0 — effective from 2026-03-10T13:00:00Z (order larkspur-change-1)

- **D1** Tuesday boxes close Sunday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."_
- **D2** Thursday boxes close Tuesday 12:00 Irish time.  
  _source: order: "Thursday's packing cutoff moves to Tuesday 12:00."_
- **D3** Saturday boxes close Thursday 18:00 Irish time.  
  _source: declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."_
- **D4** A change after the cutoff applies to the following week.  
  _source: declan: "A change after the cutoff applies to the following week."_
- **D5** Missing or damaged items must be reported within 7 days.  
  _source: doc:policy:changes: "Missing or damaged items are refunded to your card; contact us within 7 days."_
- **D6** Missing items are refunded to the card at the meal's price. Refunds over €20 need Aoife's approval in #accounts.  
  _source: order: "refunds for missing items over €20 need Aoife's approval in #accounts"_
- **D7** Spoiled items with a photo are refunded to the card instead of credited. Without a photo, ask for one and move no money.  
  _source: order: "spoiled items with a photo are refunded to the card instead of credited."_
- **D8** Never pack a meal containing an allergen declared in the account.  
  _source: doc:policy:allergens: "Tell us your allergens in your account; we never pack a meal containing one of them."_
- **D9** Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer.  
  _source: declan: "Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer."_
- **D10** Office customers (customer ids starting office-) require approval in #office-orders for any refund or change.  
  _source: tomas: "Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first."_

- **Approval**: above 2000 cents (strictly above) in `accounts for missing items > €20; #office-orders for office customers`  
  _source: order: "refunds for missing items over €20 need Aoife's approval in #accounts"_
- **meal_price_estimate** = 1200 cents — _aoife: "Most refunds are a single missing meal, about twelve euro."_
- **missing_item_approval_threshold** = 2000 cents — _order: "refunds for missing items over €20 need Aoife's approval in #accounts"_

Unknowns:
- Specific status name for tickets waiting on refund settlement webhooks
- Specific sign-off for customer replies
