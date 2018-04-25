Virtual and Downloadable Products


Final stock deduction for these products will happen according to the source selection algorithm when the order is invoiced

The merchant will not be able to manually adjust the results of the algorithm

------------------
the stock quantity would be removed as soon as a virtual or downloadable is sold and not wait for shipment
This means one of two things:

1. We don’t provide an ability to assign Virtual/Downloadable products on Sources. Make V and D products assigned to Stocks according their assignments to Websites. In this case, at the time of order placement we know that only one Source allocating V/D assigned to current Stock (in the scope of which we place order), thus we can make source deduction instantly.

But recently several guys here told us, that they want the same Multi-Sourcing support for V product as we have for Simple one (when product could be assigned to different Sources).

2. We need to run Source Selection algorithm at a time of checkout for particular product types . That will ruin abstraction we have currently, where front-end is agnostic to Multi-Sourcing at all and works the same with Single and Multi stocks placing Reservations, and introduces inconsistencies between different product types. 
Because we will make deduction for Virtual at once, but for Simple we will postpone decision till Shipment step of the order.

> I would propose that people wouldn’t want a manual step in there to decrement stock for virtual products.

the interesting thing with this is that if we have mixed order containing say, Virtual and Simple/Configurable products. We could show Source Selection for them and merchant can modify one. 
The issue mostly affect orders which consist only from V or D products. As we don’t have shipment - we loose explicit extension point at shipment time. 

And we don’t persist the results of source selection, as currently we store extension attribute `SourceCode` into the ShipmentInterface, which would not be created neither for V nor for D products.

On mixed orders
Make a compensating o
Merchant 
As soon as its invoice
Ultimate stockdeduction happens at time of invoice, adn  cant be overriden, and follows default algorithm

See Catalog > Creating Products > Virtual Product in the Magento User Guide for information about standard processing of Virtual products in Magento.
