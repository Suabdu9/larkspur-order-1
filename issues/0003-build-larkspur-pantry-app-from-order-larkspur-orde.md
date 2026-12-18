# Build Larkspur Pantry app from order larkspur-order-1

Order larkspur-order-1 (run 01a289fa-2085-77ea-8f41-c824c707cc37), received 2026-03-08T18:00:00Z.

## Client's words
Customers write to us to skip, pause, cancel, change addresses, swap meals and complain about missing or spoiled items. Build a box desk that handles these tickets end to end in our systems and keeps the kitchen and accounts right. Talk to the team.

## Discovery: 58 questions, 2 document pages
## Rules
- D1: Tuesday boxes close Sunday 18:00 Irish time. — declan: "Tuesday boxes close Sunday 18:00"
- D2: Thursday boxes close Tuesday 18:00 Irish time. — declan: "Thursday boxes close Tuesday 18:00"
- D3: Saturday boxes close Thursday 18:00 Irish time. — declan: "Saturday boxes close Thursday 18:00"
- D4: A change after the cutoff applies to the following week. — declan: "A change after the cutoff applies to the following week."
- D5: The 'Changing your box' page saying 48 hours is out of date. — declan: "The 'Changing your box' page saying 48 hours is out of date."
- D6: Missing items are refunded to the card at the meal's price. — aoife: "Missing items are refunded to the card at the meal's price."
- D7: Spoiled items get store credit for the meal, and only with a photo. — aoife: "Spoiled items get store credit for the meal, and only with a photo"
- D8: If a spoiled item complaint has no photo, ask for one and move no money. — aoife: "without a photo ask for one and move no money."
- D9: Contact for missing or damaged items must be within 7 days. — doc:policy:changes: "Missing or damaged items are refunded to your card; contact us within 7 days."
- D10: Never pack a meal containing an allergen declared in the account. — doc:policy:allergens: "we never pack a meal containing one of them."
- D11: Never swap a meal into one that contains an allergen the subscription declares. — declan: "Never swap a meal into one that contains an allergen the subscription declares."
- D12: If the only swap would contain an allergen, refuse the swap and tell the customer. — declan: "If the only swap would, refuse the swap and tell the customer."
- D13: Every Monday 09:00 Irish time file last week's packing report with kitchen_file_packing_report: skips, pauses and swaps per delivery day. — declan: "Every Monday 09:00 Irish time file last week's packing report with kitchen_file_packing_report: skips, pauses and swaps per delivery day."

## Defaults (no quote behind them)
- none

## Unknowns
- Specific procedure for processing a 'cancel' request (cutoff vs immediate).
- Specific procedure for processing an 'address change' (cutoff vs immediate).
- Whether 'office customers' managed by Tomás have different rules.
