# Card form inside the site

Customers pay for an **Order** through Square's card form on our own bouquet page, not on Square's hosted payment page. A hosted page stays payable until it is paid or deleted, so a customer could pay after a **Pickup Date** has filled up. With the form inside the site, the server checks the date right before it charges the card. This costs more to build and test.

The **Deposit** and **Balance** for a **Custom Bouquet** still use Square payment links, because Anna agrees on the date with the customer first.
