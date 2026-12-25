# Custom site with Square behind it

We build our own site for customers and use Square for the menu, orders, and payments. Square's ready-made store would be cheaper to run, but its templates limit the look, and we found only a 15-minute pickup limit, not a daily one. Building every admin tool ourselves would give full control, but Anna would depend on the developer for all of them.

## Consequences

- The site must enforce the pickup date rules itself: notice, pickup days, daily limit, and days off.
- We build one small private page where Anna changes those rules, with a sign-in and a small database. Everything else she does in Square's app.
- Not yet tested: whether Square's order data is enough to count orders per **Pickup Date**, and which card fee applies to a custom site.
