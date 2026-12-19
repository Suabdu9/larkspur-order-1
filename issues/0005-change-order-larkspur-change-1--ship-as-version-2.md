# Change order larkspur-change-1: ship as version 2.0.0

Change order larkspur-change-1 (run 01a28ee1-ac8a-7767-86f1-b19c281a312d) at 2026-03-10T13:00:00Z.
Replaces version 1.0.0 from that time on; earlier requests keep it.

## Change text
Two changes from now: refunds for missing items over €20 need Aoife's approval in #accounts (no approval was needed below €300 before), and spoiled items with a photo are refunded to the card instead of credited. Thursday's packing cutoff moves to Tuesday 12:00.

## Approval after the change
{
 "required_when": "The customer is an office customer (ID starts with 'office-') OR a missing item refund is over \u20ac20.",
 "threshold_cents": 2000,
 "strictly_above": true,
 "channel": "accounts for missing items > \u20ac20; #office-orders for office customers",
 "source": "order: \"refunds for missing items over \u20ac20 need Aoife's approval in #accounts\"",
 "changed_by": "change order"
}
