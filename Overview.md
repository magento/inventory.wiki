**Guide Info:** This guide provides information on Magento Multi Source Inventory (MSI). This information is in-progress for the MSI extension and Magento v2.3 Alpha. As features and updates are completed, additional information will be added to this guide.

***

The Magento Multi Source Inventory (MSI) extension enables you to manage your inventory across multiple locations and sales channels. MSI algorithms and features support single and multisite configurations with multiple inventory sources fulfilling orders. If you have a single store and website with one source, you may not need to enable and use MSI immediately. As your business expands and changes, add more stock, sources, update inventory, and extend to new sales channels as you need. 

There are several reasons for having multiple sources for your products.  One of these is geography. Any merchant who keeps inventory in more than one physical location, wants to ship from warehouses and brick-and-mortar stores, would benefit from configuring multiple sources in Magento.

MSI gives you the ability to:

* Create sources with specific locations (like warehouses and storefronts) and available shipping options
* Create stock to aggregate all inventory from sources for Sales Channels
* Assign products and allocate inventory to sources, including configurable product options across multiple locations
* Prioritize sources for order fulfillment, used by MSI algorithms to ensure best selections of sources 
* Support for handling concurrent checkouts and source shipment prioritization

At the heart of MSI are advanced algorithms and features to ensure smooth stock tracking and order fulfillment across your multiples sources and websites. With concurrent checkout, MSI tracks and reserves sales, preventing concurrent sales from overselling your available stock. The source selection algorithm manages the reservation of stock, prioritizes the fulfillment across your sources using warehouse stock prior to store inventory, and finally depreciates the inventory for a source when creating a shipment.

## Understanding MSI features

**Stock** represents a virtual, aggregated inventory of products for sources of your sales channels (currently these are websites). Depending on your site configuration, the stock may be assigned to one or more sales channels. Each sales channel can only have a single stock assigned to it, and a single stock can be assigned to multiple websites. Through the stock, you can modify the prioritization of sources used as orders come through a website. For example, you may want to connect sources located in Europe to a website for France, not including sources from China or the United States.

**Sources** are the physical locations where product inventory is managed and shipped for order fulfillment. These locations can include warehouses, manufacturers that ship for you, and brick-and-mortar stores. You allocate product inventory amounts to these sources, providing an aggregated total of available products to stocks. You may have multiple sources in different geographic locations by country and continent, multiple stores in a city, and so on. You may also create sources based on the type and on-hand inventory. For example, you may have a limited number of products available from your brick-and-mortar locations with an extensive inventory in your warehouses.

**Reservations** track stock requests for the entire shopping process: adding products to cart, completing checkout, and managing refunds. For available inventory and stock, reservations enter against the aggregated inventory when the customers enters a product amount and adds to cart without reducing the actual inventory amount. These reservations place a temporary hold for that amount of inventory. When the checkout completes and payment is processed, the reservations remain in place. Inventory amounts change during fulfillment with the completed invoice. Merchants can modify sources during fulfillment as stock changes and updates. 

## Sales Channels 

Sales Channels includes your store websites, selling specific products and inventory to those locations. By connecting sources to sales channels, you can directly set the available sources for available inventory and order fulfillment. 

You may have a single sales channel selling all of your products with a number of warehouses and stores as sources. With a single stock you can connect the sales channel with multiple sources for warehouses, storefronts, and manufacturers. When you add additional websites, you can add and update stocks and edit this one to expand your business.

For a multisite configuration, you may have websites for the United States, Germany, France, and Brazil. You may want to create stock for European based sources (warehouses and stores) to provide inventory to your Germany and France sales channels. A second stock may connect the US sales channels to sources in North America and Canada. And a third connecting your Brazil sales channel to sources in Brazil and Mexico. 

## Application Programming Interfaces and Export-Import Process

Other benefits of MSI are its efficient export-import process, and its Mass Action Transfer and Application Programming Interfaces (APIs).  The latter are helpful if you have many products and inventory locations. The APIs can be helpful for moving stock, creating reports, synchronizing with external Enterprise Resource Planning (ERP) systems, and so on.  

MSI has its own inventory export-import mechanism that provides the ability to export and import data from different sources independently, without affecting other existing data. For example, if you have sources in Los Angeles, Austin, and New York, you can export or import data for the Austin warehouse without affecting other sources.

## Install and upgrade MSI

MSI is supported in Magento Open Source v2.3 (Alpha) and Magento Commerce v2.3 (Alpha). You can install a fresh Magento v2.3 Alpha version or upgrade to v2.3 Alpha and install the MSI extension. The MSI extension is installed by default in Magento v2.3 Alpha. 

As an extension, MSI may have updates and releases apart from Magento Open Source and Magento Commerce.

For a fresh install, see the [Magento DevDocs Installation Guide](https://devdocs.magento.com/guides/v2.3/install-gde/bk-install-guide.html). 

**Note:** Additional information will be available for installs and upgrades of Magento and MSI code.
 
## Get started with MSI

When you first install or upgrade to MSI, your store will have one Default Source and Default Stock. To get started using MSI:

* Review and update configuration settings.
* Create sources for each location with stock, such as warehouses.
* Create stock to connect your sources and sales channels. Review and set the priority for sources.
* Allocate product inventory to sources.