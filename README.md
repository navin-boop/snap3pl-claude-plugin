# Snap3PL for Claude

Ask Claude about your Snap3PL fulfillment account in plain language. Find an
order, check stock, follow a shipment, see what is on its way to the warehouse,
review returns, and compare carrier rates.

Claude can also ask for actions, such as buying a label or cancelling an order.
Asking changes nothing. A merchant admin approves or declines each request in the
Snap3PL portal, and only an approved request is carried out. A label is charged
when you approve it. If you prefer, connect Claude so that it can only read.

## What you need

- A Snap3PL merchant account. New to Snap3PL? Start at https://snap3pl.com/get-started/
- The merchant admin sign-in. Staff users can't connect an assistant.

## Connect it

1. Add the Snap3PL plugin in Claude.
2. Connect the Snap3PL connector that comes with it. In Claude Code, run `/mcp`
   and choose snap3pl.
3. Sign in to Snap3PL and approve the connection. To let Claude only read, turn off
   "Let it ask for actions" on that screen.

There is no API key to copy. You can disconnect at any time from Settings in
the merchant portal.

## Things to ask

- "Give me this morning's Snap3PL briefing."
- "Where is order 1042?"
- "Which orders are on hold or waiting for stock?"
- "How many of SKU TEE-BLK-M can I still sell?"
- "What's the cheapest way to ship order 1042, and what's the fastest?"
- "Which returns are still open?"
- "Ask to buy the UPS Ground label for order 1042."
- "Ask to put order 1042 on hold."

## What's inside

| Skill | What it helps with |
| --- | --- |
| `order-status` | Finding an order, explaining where it is and following its tracking |
| `stock-check` | Available stock by product or SKU, and stock already on its way in |
| `shipping-rates` | Comparing carrier prices and delivery times |
| `daily-briefing` | A short summary of what needs attention today |
| `request-actions` | Asking for a label, cancellation, hold, new order, inbound shipment or return, for you to approve |

The plugin contains only text instructions and the address of the Snap3PL
connector, `https://api.snap3pl.com/mcp`. It runs no scripts and has no hooks.

## Data

When you ask a question, Claude sends the search terms or shipping details it
needs to Snap3PL at `api.snap3pl.com`, and Snap3PL returns the matching records
from your own account. Results can include your customers' names, city, state,
ZIP code and country. Street addresses, phone numbers and email addresses in your
orders are not returned. To compare rates, Snap3PL sends the parcel and
destination details to its shipping rate provider. If you ask Claude to create an
order, the customer's name, address and phone number you give are sent to Snap3PL. The plugin itself stores
nothing. Snap3PL records each lookup in your account's audit log.

Privacy policy: https://snap3pl.com/privacy/

## Help

Email support@snap3pl.com.
