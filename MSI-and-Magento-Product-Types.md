The following information details MSI and all Magento product types.

## Single and Multi Source Merchants

All products for Single Source merchants are assigned to the Default Source. You can update the quantity and thresholds. The salable quantity is the inventory quantity minus any thresholds including **Notify for Quantity Below** and **Only X Left Threshold**.

For Multi Source merchants, products are assigned to the Default Source until you add sources and quantities. 

## Configurable Products

Configuration child products work much like simple products for assigning sources, inventory management, and order fulfillment options. 

A configurable product consists of multiple child products (like simple products) for each option. You can assign sources and inventory quantities per each child product of a Configurable product. 

For example, multiple sizes and colors of a t-shirt may be available through three different sources (warehouse in New York, London, and Berlin). For each shirt size and color (or child product) you can add the sources and inventory quantities. London may have all large and extra-large sizes in two colors, New York may have all small and medium sizes in three colors, and Berlin may have all sizes and colors. 

The following images provides an example of configurable products.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-config-product.png)
:--:
*Quantities and Multiple Sources for Configurable Products*

For information creating configurable products, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/product-create-configurable.html).

## Virtual and Downloadable Products 

Virtual and downloadable products typically do not have a tracked inventory. Depending on your business, you may use these products to represent memberships, services, warranties, or subscriptions with limited availability and locations and digital downloads such as books, music, videos, and software. 

For more information about virtual products, see the [Magento User Guide](http://docs.magento.com/m2/ce/user_guide/catalog/product-create-virtual.html).

For Multi Source merchants, assign sources and inventory quantities per product. For Single Source merchants, all products are assigned to the Default Source.

When the order is invoiced, MSI deducts the final stock amount according to the Source Selection Algorithm. Unlike regular products, you cannot manually adjust the results of the algorithm for virtual and downloadable products. The stock quantity is deducted as soon as a virtual or downloadable product is invoiced (without requiring a shipment).

## Grouped Products

A Grouped Product is made up of simple standalone products that are presented as a Grouped Product. Multisource Grouped Products are different from single source only when it comes to assigning sources when you create the individual simple products for the grouped product.

You assign the multiple sources for the simple products on the Assign Sources page, which you get to through the New Product page (Admin > Catalog > Products > Add Product > Sources > Assign Sources).

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-grouped-qty-per-source.png)
:--:
*Quantity Per Source for Grouped Product*

For more information on Grouped products, see the [Magento User Guide](http://docs.magento.com/m2/ce/user_guide/catalog/product-create-grouped.html).

## Bundle Products

A bundle is a build-your-own, customizable product. Items in a bundle can be based on Simple Products or Virtual Products, both of which can have multiple sources.

You create Bundle Products by choosing Bundle Products from the Add Product menu on the Products page, and then adding products to the bundle. As with Grouped products, MSI only affects the ability to use multiple sources for the products that form the Bundle and not the Bundle product itself.

For more information on Bundle products, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/product-create-bundle.html).
