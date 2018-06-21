**Note:** This page is planned for revision.

***

It is not required to assign sources for virtual and downloadable products.  However, if you have a business need to do so, you can assign these products to sources.

Virtual and downloadable products are intangible items such as memberships, services, warranties, or subscriptions, and digital downloads of books, music, videos, or other products. Virtual products can be sold individually, or included as Grouped Products or Bundled Products.

See Catalog > Creating Products > [Virtual Product](http://docs.magento.com/m2/ce/user_guide/catalog/product-create-virtual.html) in the Magento User Guide for information about standard processing of virtual products in Magento.

You only handle multisource virtual products differently than single source when it comes to assigning sources when you create the product, which you do not do with single source products.  You assign the multiple sources on the Assign Sources page, which you get to through the New Product page (Admin > Catalog > Products > Add Product > Sources > Assign Sources).

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources2.png)
:--:
*Assign Sources Page*

When the order is invoiced, the system reduces the final stock amount according to the Source Selection Algorithm.

Unlike regular products, you cannot manually adjust the results of the algorithm for virtual and downloadable products. The stock quantity is lowered as soon as a virtual or downloadable product is invoiced (it does not wait for shipment, as with single source).

Like Simple products, Virtual and Downloadable products can be assigned to sources, the sources are assigned to stocks, and a stock is assigned to each website.
