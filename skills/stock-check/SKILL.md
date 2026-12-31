---
name: stock-check
description: Check stock held at Snap3PL. Use when the user asks how many units they have or can sell, what is low or out of stock, whether an order can be filled, or what inventory is on its way to the Snap3PL warehouse.
---

# Stock check

1. Look the product up with `check_stock`, by SKU when the user gives one and by
   name otherwise. If a name matches several variants, show each one. For what is
   running low, set `low_stock_only`.
2. If anything is low or out, call `list_inbound_shipments` to see whether more is
   already on the way.
3. Lead with the number the user can still sell, then what is reserved for open
   orders, then what is inbound.

## Rules

- Keep on-hand, reserved, damaged and available separate. On-hand stock includes
  damaged units and units promised to orders, so it isn't what the user can sell.
- Inbound stock isn't sellable until the warehouse has received it. Don't add it
  to the available number.
- "Low" means Snap3PL marked the product `lowStock`, using the level set for that
  product.
- At most 50 products come back. If `total` is higher than `showing`, say the list
  is partial and offer to search by SKU or name.
- Checking stock changes nothing. To tell the warehouse that more is coming, use
  the `request-actions` skill.

For more than three products, use a table with SKU, product, available, reserved
and inbound.
