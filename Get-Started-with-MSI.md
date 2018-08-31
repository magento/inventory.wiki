![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) This content is new and in-progress for MSI and includes content for "in development" and 1.0.0 Beta features. Information may change depending on development.


***


With MSI installed and enabled, all of your inventory and order management through MSI.

Typically, merchants fall into two categories: Single Source and Multi Source. The number of sources determines your first getting started steps with MSI. All merchants start with a Default Stock and Default Source with options to edit the details or add more stock and sources.

The following information details the initial changes with MSI installed and how to best get started:

* [Inventory and Migrations with MSI](#inventory-and-migrations-with-msi)
* [Single Source Merchant](#single-source-merchant)
* [Multi Source Merchant](#multi-source-merchant)
* [Understanding Default Source and Default Stock](#understanding-default-source-and-default-stock)

## Inventory and Migrations with MSI

When first installing or upgrading and enabling MSI, the following initial changes complete:

* A Default Source and Default Stock are added. You should not disable these defaults.
* All products and inventory quantities are associated to the Default Source.
* The Default Stock is associated with your main website and Default Source.

All MSI features are available out-of-the-box including Source Selection Algorithm and Concurrent Checkout to match order quantities to sources and order fulfillment. Depending on your websites, stores, and merchant type, you can create additional stock and sources, assigning inventory amounts, and more.

You are considered a Single Source merchant/mode until you start adding custom sources and stocks to your installation. Single Source merchants can expand and start [Multi-Sourcing](#becoming-a-multi-source-merchant) with a few additional steps.

Beyond Admin UI options, MSI supports Magento [import/export](https://github.com/magento-engcom/msi/wiki/MSI-Import-and-Export-Product-Data) features for modifying SKU associated sources, inventory quantities, and stock status (in/out of stock) and [Mass Actiol Tools](https://github.com/magento-engcom/msi/wiki/Mass-Action-Tool). We also provide APIs for modifying quantities (doc link coming soon).

## Single Source merchant

Single source merchants have a single location that manages on-hand inventory and fulfills orders. Typically, you have multiple websites (or sales channels) selling products from the same catalog, inventory, and location.

For example, you have one website or a multisite implementation with sites for the United States, Germany, France, and Brazil all pulling products from one large warehouse. This single source manages all inventory quantities, shipments, and returns regardless of which sales channel receives the order.

To get started, we recommend:

1. [Configure global settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings) for your store's inventory as needed.
2. [Update the Default Source](https://github.com/magento-engcom/msi/wiki/Create-Sources) with information for your single inventory location. You don't need to create additional sources.
3. [Update the Default Stock](https://github.com/magento-engcom/msi/wiki/Create-Stock#modify-stock). Ensure all of your websites are selected as sales channels. As you add new websites, Magento automatically adds them to the Default Stock. You don't need to create additional sources.
4. Complete any further [configurations per product](https://github.com/magento-engcom/msi/wiki/Assign-Inventory-and-Product-Notifications) for quantity thresholds, [backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders), and so on.

**Note:** If you add new locations to ship products, you can add sources and stocks anytime in Magento to begin Multi Sourcing. MSI scales with your expanding business out-of-the-box.

### Becoming a Multi Source merchant

As your business grows, a Single Source merchant may add new stores, warehouses, drop shippers, and more. To become a Multi Source merchant:

1. [Add Custom Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources) for each new shipment location. You will only use the Default Source for Bundle and Grouped products.
2. [Add and update Custom Stocks](https://github.com/magento-engcom/msi/wiki/Create-Stock) as needed for your new sources. You can assign sources to your custom stocks. You will only use the Default Stock for Bundle and Grouped products.
3. [Update source assignments and quantities](https://github.com/magento-engcom/msi/wiki/Assign-Inventory-and-Product-Notifications) for your products. You can also use the [Mass Action Tools](https://github.com/magento-engcom/msi/wiki/Mass-Action-Tool) and Magento [Import-Export feature](https://github.com/magento-engcom/msi/wiki/MSI-Import-and-Export-Product-Data) to quickly add sources and product data.

## Multi Source merchant
Multi source merchants have one website or a multisite implementation managing on-hand inventory and fulfilling orders through multiple locations. This is called multi sourcing.

For example, you have a multisite implementation with sites for the United States, Germany, France, and Brazil. Your business includes a number of warehouses and stores in these countries and drop shipper services that manage all inventory stock and fulfill orders. These locations and websites become sources and stocks in Magento. New stocks for the Americas and Europe would have websites and sources assigned based on locales, countries and services.

To get started, we recommend:

1. [Configure global settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings) for your store's inventory as needed.
2. [Add Customn Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources) for your inventory locations: warehouses, stores, distribution centers, and drop shippers.
3. [Add Custom Stocks](https://github.com/magento-engcom/msi/wiki/Create-Stock) for your websites and other sales channels for one or more sources. Configure sources in priority from top-to-bottom.
4. [Assign sources to your products](https://github.com/magento-engcom/msi/wiki/Assign-Inventory-and-Product-Notifications). You can also use the [Mass Action Tools](https://github.com/magento-engcom/msi/wiki/Mass-Action-Tool) and Magento [Import-Export feature](https://github.com/magento-engcom/msi/wiki/MSI-Import-and-Export-Product-Data) to quickly add sources and product data.
5. Complete any further configurations per product for quantity thresholds, [backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders), and so on to calculate accurate Salable Quantity.

## Understanding Default Source and Default Stock
![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) Currently in the **MSI Minimal Viable Product (MVP) release**, there are limitations for Default Source and Default Stock to remember when configuring and using MSI.

The following information provides merchant and technical details. This information will be updated as we continue developing MSI.

* The MSI MVP release [does not have Bundle and Grouped products support](https://twitter.com/iminyaylo/status/969669868596408320). MSI supports these product types only when assigned to Default Source/Default Stock (which are pre-created by the system at the time of MSI installation). In future MSI releases, we will expand support for composite products.
* You **cannot** unassign Default Source from Default Stock.
* You **cannot** disable the Default Source.
* You **cannot** assign Default Source to a Custom Stock. Currently when building an index for a custom Stock, the system would not be able to handle Grouped and Bundle products that could be potentially assigned to the Default Source.
* You **cannot** assign Custom Sources to Default Stock. This is due to how the index for Default Stock is implemented. In the MSI MVP release, the system re-uses the Stock Status legacy index (`cataloginventory_stock_status` MySQL table) built by CatalogInventory module. MSI wraps it with MySQL View to make the index contract look the same as for other Multi Stock indexes created for custom stocks:
```sql
         Create View: CREATE ALGORITHM=UNDEFINED DEFINER=`root`@`localhost` SQL SECURITY DEFINER VIEW `inventory_stock_1` AS select distinct `legacy_stock_status`.`product_id` AS `product_id`,
         `legacy_stock_status`.`website_id` AS `website_id`,
         `legacy_stock_status`.`stock_id` AS `stock_id`,
         `legacy_stock_status`.`qty` AS `quantity`,
         `legacy_stock_status`.`stock_status` AS `is_salable`,
         `product`.`sku` AS `sku`
         from
         (
         	`cataloginventory_stock_status` `legacy_stock_status`
         	join
         	`catalog_product_entity` `product`
         	on
         	((`legacy_stock_status`.`product_id` = `product`.`entity_id`))
     	 )
```
