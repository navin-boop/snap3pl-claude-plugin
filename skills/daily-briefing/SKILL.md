---
name: daily-briefing
description: Summarize what needs attention in a Snap3PL account. Use when the user asks for a Snap3PL briefing, a morning summary, what's going on at the warehouse, or what they should deal with today.
---

# Daily briefing

Gather these, in parallel where possible. Each call takes one status, so make one
call per status and use the `total` it returns for counts:

1. `search_orders` for orders that need someone: `EXCEPTION`, `ON_HOLD` and
   `AWAITING_STOCK`.
2. `search_orders` for orders in progress: `RECEIVED`, `PICKING` and `PACKED`.
3. `list_inbound_shipments` for deliveries not completed or cancelled.
4. `list_returns` for returns still open: `REQUESTED`, `APPROVED`, `IN_TRANSIT` and
   `RECEIVED`.

If orders are waiting for stock, check those SKUs with `check_stock`.

## Write it like this

Start with one sentence: how many things need attention, or that nothing does.
Then up to three short sections, leaving out any that are empty:

- **Needs you**: each problem order with its number, its status and when it was
  ordered. Oldest first, five at most, then say how many more there are.
- **Moving**: counts of orders in progress and deliveries on the way in.
- **Returns**: open returns, with those waiting on a decision first.

End with the one thing worth doing first.

## Rules

- Take counts from `total`, not from the number of rows shown.
- Why an order is on hold isn't included. Say to open it in the portal.
- If one lookup fails, give the rest and name what is missing. Don't show it as
  zero.
- Keep it under 200 words unless the user asks for more.
- A briefing only reads. Don't send any requests unless the user then asks for one.
