# Overview of the Magento Multisource Inventory Extension 
 
The Multisource Inventory (MSI) extension to Magento enables you to specify the physical location of products. You use these locations to fulfill customers’ orders that you sell through your websites. When managing Magento web sites, these product locations are called sources.
 
# Choosing Whether to Use MSI
 
If you have a Magento installation that uses multiple web sites, fed by multiple warehouses of products, then the Multisource feature is advantageous and a good choice.  If you currently only have a single source of products feeding one or more web sites, then the MSI extension wouldn’t be useful at the moment, but you could use it in the future if you expand to using multiple warehouses.
 
There are several reasons for having multiple sources for your products.  One of these is geography; do you have physically separated warehouses in different cities or countries? Another is whether your shipping companies have different drop locations; another is whether you have vendors supplying products at different locations.
 
A further important feature that is built upon having multiple sources of inventories is that of sales channels.  These sales channels must be able to support sales through inventories across geographies as large as the populations that are being exposed to the sales channels. 

So, once you make the decision to use the MSI extension, your first step is to install it.  Once installed, you need to set it up (configure it).  The first step in configuration is to create sources.
 
# Create Sources

You create sources on the New Source page.

 ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-new-source.png) 
After you create your sources, you create stocks and assign your sources to them. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-new-stock.png) 
 
By default, new stock is assigned to your Main Website, if that is the only site you have, or you can assign stock to any of multiple websites if you have a multisite installation. This is part of the built-in Sales Channels functionality.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-sales-channels.png)

 
With a multisite configuration, you can tailor the stocks based upon geography.  For example, if you have a website targeted to a Swiss base of customers, you can fulfill that website from a Swiss warehouse, while feeding an American website with products from an American warehouse. 
 
# Source Algorithm
 
When configuring your sources, you can specify which sources supply stock to a specific web site.  As an administrator for a site targeting Algerian customers making purchases through an Algerian site, you can send products from Algerian warehouses.  You can also specify alternative sources to supply stock to that site and prioritize the sources.  The delivery algorithm in MSI will consider the priority you set on each source when shipments are created. For example, if you have a site targeted to English customers, you can configure the sources to first use an English source by default, but if that source runs out of stock, the algorithm then goes to an Irish or French source.
 
It is also possible to have alternative algorithms to prioritize sources, if you extend the MSI feature with custom development.  You could have one priority algorithm based upon geography, and another based upon expense of stock or other customer attribute.  When the cost of stock changes, you could easily change algorithms to ensure the lowest cost to the customer.


