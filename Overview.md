**Guide Info:** This guide provides information on Magento Multi Source Inventory (MSI). This information is in-progress for the MSI extension (Alpha and Beta), supported on Magento v2.3 (Alpha). As features and updates are completed, additional information will be added to this guide.

***

The Magento Multi Source Inventory (MSI) extension enhances inventory management, enabling you to manage inventory across multiple locations and sales channels with concurrent checkout protection and shipment matching algorithms. MSI features and algorithms best support single and multisite configurations with multiple inventory sources fulfilling orders. If you have a single store and website with one source, you may not need to enable and use MSI immediately. As your business expands and changes, add more stock, sources, update inventory, and extend to new sales channels as you need. 

MSI helps all merchants regardless of size, and scales as your business grows. It supports all product types, simple to bundle products, including downloads and virtual products. Manage your inventory regardless of warehouse location, type of product or service, or sales channel. Automatically ship from multiple warehouses, brick-and-mortar stores, distribution centers, and drop shipping to complete orders with a focus on balanced inventory, shipping costs, and more.

MSI gives you the ability to:

* Create sources with specific locations (like warehouses and storefronts) and available shipping options
* Create stock to aggregate a virtual inventory from all or some sources 
* Associate stock to sales channels (websites and extended options) with prioritized sources
* Override and rerun source matching for order shipments
* Ship partial and distributed shipments from multiple locations 
* Track, update, and transfer inventory quantities per source
* Receive notifications for low available/salable inventory, out-of-stock, and backorders
* Extend algorithms for customized source and order matching per sales channel
* Integrate with 3rd party inventory systems, warehouses, and order management using MSI APIs

At the heart of MSI are advanced algorithms and features to ensure smooth stock tracking and order fulfillment across your multiples sources and websites. With concurrent checkout, MSI tracks and reserves sales, preventing concurrent sales from overselling your available stock. The source selection algorithm manages the reservation of stock, prioritizes the fulfillment across your sources using warehouse stock prior to store inventory, and finally deducts inventory for a source when creating a shipment.

This guide introduces these concepts, examines the algorithms, and details steps to get started with MSI.

## Understanding MSI features

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-diagram.png)
:--:
*Multi Source Inventory management in Magento*

[**Sources**](https://github.com/magento-engcom/msi/wiki/Create-Sources) are the physical locations where product inventory is managed and shipped for order fulfillment, or where services are available. These locations can include warehouses, brick-and-mortar stores, distribution centers, and drop shippers. You allocate inventory quantities to these sources, and MSI automatically aggregates the total salable products for your stocks. You may have multiple sources in different geographic locations by country and continent, locations in a city, based on the type of inventory, even services. For example, you may have a limited number of products available from your brick-and-mortar locations with an extensive inventory in your warehouses, and services in key locations with limited availability. You start with a Default Source you can update but not disable.

[**Stock**](https://github.com/magento-engcom/msi/wiki/Create-Stock) represents a virtual, aggregated inventory of products for sources of your sales channels (currently these are websites). Depending on your site configuration, the stock may be assigned to one or more sales channels. Each sales channel can only have a single stock assigned to it, and a single stock can be assigned to multiple websites. Through the stock, you can modify the prioritization of sources used as orders come through a website. For example, you may want to connect sources located in Europe to a website for France, not including sources from China or the United States. You start with a Default Stock you can update but not disable. 

**Reservations** track stock requests for the entire shopping process: adding products to cart, completing checkout, and managing refunds. For available inventory and stock, reservations enter against the aggregated inventory when the customers enters a product amount and adds to cart without reducing the actual inventory amount. These reservations place a temporary hold for that amount of inventory. When the checkout completes and payment is processed, the reservations remain in place. Inventory amounts change during fulfillment with the completed invoice. Merchants can modify sources during fulfillment as stock changes and updates. 

**Sales Channels** represents entities selling your inventory. MSI includes Magento store websites out-of-the-box and supports extensions for additional channels (for example, B2B customers groups and store views). Sales Channels can only be associated to one Stock. In the case of website sales channels, you can have multiple websites associated to the same stock.

**Salable Quantity** provides the calculated virtual inventory of products, taking into account configured thresholds. Stocks determine the final salable amount available across all assigned sources for associated sales channels. This differs from Quantity which is the total number of products at the source regardless of thresholds.

**Quantity per Source** replaces the Quantity column if you add multiple sources. This column displays the total number of products available per source regardless of thresholds. If you only have the Default Source configured, the Quantity column displays. 

[**Source Selection Algorithm**](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings) analyzes and determines the best match for sources and shipping using order information for determining shipping costs, aggregated stock quantities, source location against destination, and additional configured settings. The algorithm then provides a list of source items with quantities to deduct per each source item.

## Bulk Editing Product Inventory

For large catalogs, assigning inventory per source through the Magento Admin may be overwhelming. MSI supports assigning inventory amounts using the Mass Action Transfer utility and [Export - Import features](https://github.com/magento-engcom/msi/wiki/Using-MSI-with-Products) using `.csv` files. 

MSI has an advanced inventory Export - Import mechanism to export and import data from different sources independently, without affecting other existing data. For example, if you have sources in Los Angeles, Austin, and New York, you can export or import data for the Austin warehouse without affecting other sources.

## APIs

MSI provides APIs for moving stock, creating reports, synchronizing with external Enterprise Resource Planning (ERP) systems, and so on. See documentation in this wiki for API information. We'll add tutorials and documentation as available.

## Install and Upgrade MSI

MSI is supported in Magento Open Source v2.3-alpha and Magento Commerce v2.3-alpha. You can install a fresh Magento version or upgrade to v2.3-alpha and install the MSI extension. The MSI extension is installed by default in Magento v2.3-alpha. 

As an extension, MSI may have updates and releases apart from Magento Open Source and Magento Commerce.

For a fresh install, see the [Magento DevDocs Installation Guide](https://devdocs.magento.com/guides/v2.3/install-gde/bk-install-guide.html). 

### Beta MSI Install

#### Fresh MSI and Magento Install
You can install MSI Beta1 on top of your Magento 2.3.0-alpha. For a fresh installation, MSI modules will preserve default behavior and will be installed and enabled if unless configured explicitly. 

We provide the [Magento Inventory Composer Installer](https://github.com/magento-engcom/inventory-composer-installer) to install the stand-alone [Magento Inventory Metapackage](https://github.com/magento-engcom/inventory-composer-metapackage).

Add the following lines to your `composer.json`:

```
"require": {
    "magento/product-community-edition": "2.3.0-alpha",
    "magento/inventory-composer-metapackage": "1.0.0-beta"
  },
```

**Note for Magento Commerce 2.3.0-alpha:** The `ScalableInventory` module is no longer included with Magento Commerce 2.3. MSI replaces this module. No additional changes are required for a fresh install.

#### Upgrading to MSI

**Important for Magento Commerce 2.3.0-alpha:** Prior to upgrading to 2.3.0-alpha and MSI Beta 1.0.0, you must disable the `ScalableInventory` module in `composer.json`. MSI replaces this module.

When upgrading an existing Magento installation, MSI modules will be disabled by default. To enable the MSI modules, use the `magento module:enable` command. For more information please reference to [Magento Developers Documentation](https://devdocs.magento.com/guides/v2.2/install-gde/install/cli/install-cli-subcommands-enable.html).

**Note:** If you have issues or receive an error, please provide the issue or message in the Community Engineering [MSI Slack](https://magentocommeng.slack.com/messages/C5FU5E2HY). We will verify and provide updates. For example: `The requested package magento/inventory-composer-metapackage could not be found in any version`.

## Get Started with MSI

With MSI installed, you can get started! See [Get Started with MSI](https://github.com/magento-engcom/msi/wiki/Get-Started-with-MSI) for initial changes, migration, and recommended steps for Single and Multi Source merchants.