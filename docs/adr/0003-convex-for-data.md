# Convex for data

We store the date rules, held spots, and the order details needed to count spots in Convex. Square stays the place where Anna sees orders and payments. Neon was the other option: DrillMap already uses it, and its standard Postgres is easier to move away from. Convex builds in what this site needs around payments: changes that fully happen or don't happen at all, timers, and photo storage.

## Consequences

- The server code is written for Convex, so moving to another database means rewriting it.
- An order touches both Square and Convex, so the payment flow needs an early end-to-end test.
