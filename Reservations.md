##   Reservation Mechanism and its APIs

[[MSI/admin-ui/reservations.png]]

**Reservation** - the entity responsible for reservations, created to keep inventory amount (product quantity) up-to-date. It is created to have a state between order creation and inventory deduction (deduction of specific SourceItems). At the following status, nothing is deducted from SourceItem records. Introducing Reservation entity we could be sure that we would not sell more products than we have in our inventory even if latency between order placement and order processing (deduction of specific SourceItems) is big.
Reservations are append only operations and help us to prevent blocking operations and race conditions at the time of checkout. 

### Description of Order Placement operation Step by Step:

Initial conditions. 
There are 3 physical sources: Source A, Source B, Source C and 
There is Product with SKU-1 which is stored on each of these sources in next quantity:
* SourceItem A — 20
* SourceItem B — 25
* SourceItem C — 10 

There is the only sales channel (Default Website)
For this sales channel, we create a virtual aggregated stock - Stock A and assign all existing physical sources to it. Thus, StockItem A for SKU-1 has the Quantity  20+25+10 = 55

When a customer comes to the website, the system detects Stock which should be used (in our case Website -> Stock A), in the scope of this Stock we choose StockItems for product quantity retrieval. In our case for SKU-1


