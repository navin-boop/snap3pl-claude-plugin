---
name: shipping-rates
description: Compare carrier rates through Snap3PL. Use when a Snap3PL merchant asks what it costs to ship an order or parcel, which carrier or service is cheapest or fastest, or whether a delivery date can be met.
---

# Shipping rates

1. For an existing order, pass its number to `compare_rates`. For a parcel that
   isn't an order, get the full destination address and the weight from the user
   first, and the box size if they know it. Weight is in ounces and size in inches,
   so convert if needed. Never invent a weight or size.
2. Call `compare_rates` once. Call it again only if the details change,
   because each call asks the carriers for live prices.
3. Recommend one option in the first line and say why. Then show the cheapest, the
   fastest and any good middle option in a table with carrier, service, price and
   delivery estimate.

## Rules

- Show prices exactly as returned, with their currency. Don't add or estimate fees.
- Call them quotes. The final price can change if the weight, size or address
  changes.
- If the user gives a deadline, leave out services that miss it, and say when an
  option has no delivery estimate.
- If no rates come back, repeat the reason Snap3PL gave and say what is missing.
- Comparing rates buys nothing. If the user wants the label, use the
  `request-actions` skill, and never say a label was bought before it is approved.
