Virtual and Downloadable Products

Virtual and downloadable products are intangible items such as memberships, services, warranties, or subscriptions, and digital downloads of books, music, videos, or other products. Virtual products can be sold individually, or included as Grouped Products or Bundled Products.

See Catalog > Creating Products > Virtual Product in the Magento User Guide for information about standard processing of Virtual products in Magento.

MSI affects the handling of Virtual and Downloadable products in that final stock deduction for multisource virtual products will happen according to the source selection algorithm when the order is invoiced.
 
You will not be able to manually adjust the results of the algorithm. The stock quantity is removed as soon as a virtual or downloadable is sold (it does not wait for shipment, as with single source).

This means one of two things:

1. We don’t provide an ability to assign virtual downloadable products on Sources. Virtual down loadable products are assigned to Stocks according their assignments to Websites. At the time of order placement there is only one Source allocating virtual downloadable product assigned to current Stock (in the scope of which we place order), so the application can instantly reduce the inventory.

But recently several guys here told us, that they want the same Multi-Sourcing support for V product as we have for Simple one (when product could be assigned to different Sources).

2. We need to run Source Selection algorithm at a time of checkout for particular product types . That will ruin abstraction we have currently, where front-end is agnostic to Multi-Sourcing at all and works the same with Single and Multi stocks placing Reservations, and introduces inconsistencies between different product types. 
Because we will make deduction for Virtual at once, but for Simple we will postpone decision till Shipment step of the order.

> I would propose that people wouldn’t want a manual step in there to decrement stock for virtual products.

the interesting thing with this is that if we have mixed order containing say, Virtual and Simple/Configurable products, We could show Source Selection for them and merchant can modify one. 

The issue mostly affect orders which consist only from V or D products. As we don’t have shipment - we lose explicit extension point at shipment time. 

And we don’t persist the results of source selection, as currently we store extension attribute `SourceCode` into the ShipmentInterface, which would not be created neither for V nor for D products.

On mixed orders
Make a compensating 
o Merchant 
As soon as its invoice
Ultimate stock deduction happens at time of invoice, cant be overriden, and follows the default algorithm

