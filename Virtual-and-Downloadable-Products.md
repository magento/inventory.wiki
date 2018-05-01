Virtual and downloadable products are intangible items such as memberships, services, warranties, or subscriptions, and digital downloads of books, music, videos, or other products. Virtual products can be sold individually, or included as Grouped Products or Bundled Products.

See Catalog > Creating Products > Virtual Product in the Magento User Guide for information about standard processing of virtual products in Magento.

You only handle multisource virtual products differently than single source when it comes to assigning sources when you create the product, which you do not do with single source products.  You assign the multiple sources on the Assign Sources page, which you get to through the New Product page (Admin > Catalog > Products > Add Product > Sources > Assign Sources).

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources2.png)
:--:
*Assign Sources Page*

When the order is invoiced, the system reduces the final stock amount according to the Source Selection Algorithm.

Unlike regular products, you cannot manually adjust the results of the algorithm for virtual and downloadable products. The stock quantity is lowered as soon as a virtual or downloadable product is sold (it does not wait for shipment, as with single source).

This means one of two things:

1. We don’t provide the ability to assign virtual downloadable products on Sources. Virtual downloadable products are assigned to stocks according to their assignments to websites. 

When an order is placed, there is only one source allocating the virtual downloadable product assigned to the current stock, so the application can instantly reduce the inventory.

However, some people want the same multi-sourcing support for virtual products as there is for simple products (when product could be assigned to different Sources).

2. We need to run Source Selection algorithm at a time of checkout for particular product types. That will ruin abstraction we have currently, where front-end is agnostic to Multi-Sourcing at all and works the same with Single and Multi stocks placing Reservations, and introduces inconsistencies between different product types. 
Because we will make deduction for Virtual at once, but for Simple we will postpone decision till Shipment step of the order.

> I would propose that people wouldn’t want a manual step in there to decrement stock for virtual products.

the interesting thing with this is that if you have a mixed order containing say, Virtual and Simple/Configurable products, Source Selection could be shown, and you can modify one. 

The issue mostly affects orders that consist only from V or D products. As we don’t have shipment, we lose explicit extension point at shipment time. 

And we don’t persist the results of source selection, as currently we store extension attribute `SourceCode` into the ShipmentInterface, which would not be created neither for V nor for D products.

On mixed orders
Make a compensating 
o Merchant 
As soon as its invoice
Ultimate stock deduction happens at time of invoice, cant be overriden, and follows the default algorithm

