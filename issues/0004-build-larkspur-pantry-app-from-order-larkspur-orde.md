# Build Larkspur Pantry app from order larkspur-order-1

Order larkspur-order-1 (run 01a28ee1-ac8a-7767-86f1-b19c281a312d), received 2026-03-08T18:00:00Z.

## Client's words
Customers write to us to skip, pause, cancel, change addresses, swap meals and complain about missing or spoiled items. Build a box desk that handles these tickets end to end in our systems and keeps the kitchen and accounts right. Talk to the team.

## Discovery: 58 questions, 2 document pages
## Rules
- D1: Tuesday boxes close Sunday 18:00 Irish time. — declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."
- D2: Thursday boxes close Tuesday 18:00 Irish time. — declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."
- D3: Saturday boxes close Thursday 18:00 Irish time. — declan: "Tuesday boxes close Sunday 18:00, Thursday boxes Tuesday 18:00, Saturday boxes Thursday 18:00."
- D4: A change after the cutoff applies to the following week. — declan: "A change after the cutoff applies to the following week."
- D5: Missing or damaged items must be reported within 7 days. — doc:policy:changes: "Missing or damaged items are refunded to your card; contact us within 7 days."
- D6: Missing items are refunded to the card at the meal's price. — aoife: "Missing items are refunded to the card at the meal's price."
- D7: Spoiled items get store credit for the meal, and only with a photo. — aoife: "Spoiled items get store credit for the meal, and only with a photo; without a photo ask for one and move no money."
- D8: Never pack a meal containing an allergen declared in the account. — doc:policy:allergens: "Tell us your allergens in your account; we never pack a meal containing one of them."
- D9: Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer. — declan: "Never swap a meal into one that contains an allergen the subscription declares. If the only swap would, refuse the swap and tell the customer."
- D10: Office customers (customer ids starting office-) require approval in #office-orders for any refund or change. — tomas: "Office customers (customer ids starting office-) are mine: any refund or change on an office order needs my approval in #office-orders first."

## Defaults (no quote behind them)
- approval.threshold_cents

## Unknowns
- Specific status name for tickets waiting on refund settlement webhooks
- Maximum refund amount for automatic processing for non-office customers
- Specific sign-off for customer replies
