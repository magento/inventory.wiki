##   Reservation Mechanism and its APIs

[[MSI/admin-ui/reservations.png]]

**Reservation** - the entity responsible for reservations, created to keep inventory amount (product quantity) up-to-date. It is created to have a state between order creation and inventory deduction (deduction of specific SourceItems). At the following status, nothing is deducted from SourceItem records. Introducing Reservation entity we could be sure that we would not sell more products than we have in our inventory even if latency between order placement and order processing (deduction of specific SourceItems) is big.
Reservations are append only operations and help us to prevent blocking operations and race conditions at the time of checkout. 

