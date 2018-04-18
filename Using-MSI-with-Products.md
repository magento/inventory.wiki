The following information describes the special configurations to consider when implementing MSI with products.

For basic information about working with products in Magento, see the Products documentation (Catalog > Products in the Magento User Guide) that describes how to create and maintain stocks of products.  

# Sources and Stock
If you do not create stock in your website, you will not be able to connect your products to their sources in your inventory.  In order to sell products, or stock, from your website, you must have the stock assigned to the source, such as a warehouse, that the stock comes from.

As described in the Assign Stock to Sites part of this chapter, new stock is created by default when you create a new website, and you can then assign that stock (and any other stock) to any of multiple websites if you have a multisite installation. 

The remainder of this section describes how you can update the default Source for products from the product edit page, and update the quantity of stock on the same Sources grid on that page. You can see the new source and quantity under Default Source in the Sources section of the product when you save it.

Specifically, the following subjects are described in this section:

* Assigning Products to Sources
* Modifying Quantity for Products by Source
* Transferring Quantity between Sources for a Product
* Modifying Other Settings by Source for a Product
* Modifying Source Assignment and Quantity During Import
* Exporting Source Information
* Mass Action Transfer

# Assigning Products to Sources
To assign products to sources, open the Products page by tapping Catalog on the Admin menu and then choosing Products. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-products.png)
:--:
*Products Page*

Then open the Edit Product page for the particular product you want by clicking Edit in the Action column for that product's row. The Edit Product page opens.  Scroll down the Edit Product page to the Sources area.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Sources Area of Edit Product Page*  

To assign a source to the product, tap the Assign Sources button, and the Assign Sources page opens.  

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources2.png)
:--:
*Assign Sources Page*

Assign a source by tapping the checkbox next to the source you want.  Then tap the Done button, the Assign Sources page closes, and you are returned to the Edit Product page. There you can see the new sources assigned to the product.  

# Modifying Quantity for Products by Source

If you aren't on the Edit Product page already, go to Admin > Catalog > Products. There click Edit for the product in the Action column of the table, and the Edit Product page opens. Scroll down to the Sources area.

To change the quantity of product in stock, change the number in the Qty field for the source.  

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Assigned Sources*

When you are done, tap the Save button.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-edit-product-save-button.png)
:--:
*Edit Product Save Button*

# Transferring Quantity between Sources for a Product
To transfer stock between sources, go to the Sources area of the Edit Product page, tap the Assign Sources button, and assign to the product the sources between which you want to transfer stock.  Then return to the Sources area of the Edit Product page and change the numbers in the Qty column as necessary. When you are done, tap Save.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Multiple Sources Available to Transfer Stock*

# Modifying Other Settings by Source for a Product
You can also adjust other settings in the Assign Sources grid. These include the Source Item Status, the Notify Quantity, and whether to use the default setting for notification.  

Source Item Status: This is either In Stock or Out of Stock.

Notify Quantity: The number of items left in stock before notifications are sent warning of low remainder. 

Notify Quantity Use Default: If the checkbox is checked, then the system uses the default, which is set in the Advanced Inventory page. 

See the Notification section of this chapter for more about configuring product notifications. 

For general information about notifications, see Getting Started > Basic Configuration > Store Admin > Message Inbox in the Magento User Guide.

# Import-Export

Magento has functionality to enable you to import and export data files of your inventory.  The MSI extension has extended features enabling import and export of data describing the sources of your stock, and MSI also has the Mass Action Transfer utility.  

For a description of the standard Magento import-export functionality, see Operations > System > Data Transfer in the Magento User Guide. 

##  Modifying Source Assignment and Quantity During Import

You import inventory data with the utility on the Import page. To open the Import page, tap System on the Admin panel, then under Data Transfer choose Import.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-import.png)
:--:
*Import Page*

When importing data with MSI, the source_code and quantity columns in the input file enable you to describe the source assignment and quantity of your stock. This allows you to update and correct any inaccuracies in inventory records regarding sources and quantities of stock in a spreadsheet rather than one at a time through the application interface.  You can also export the same type of information as needed. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-import-export-data.png)
:--:
*Import-Export Data*

For general information about importing data into Magento, see Operations > System > Data Transfer > Import in the Magento User Guide.

##  Exporting Source Information

To open the Export page, tap System on the Admin panel, and then under Data Transfer choose Export.

To specifically export source information, choose Stock Sources from the Entity Type menu.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-export-stock-sources.png)
:--:
*Export Stock Sources*

Note that if a product does not have an SKU, information for that product is not exported. 

For general information about exporting data from Magento, see Operations > System > Data Transfer > Export in the Magento User Guide.  

##  Using Mass Action Transfer

You can use the use the Mass Action feature when you want to transfer inventory between sources, but do not want  to edit each product individually. This can save you a great deal of time with large inventories.  

Also, if you need to transfer a large quantity of products, mass action is the only way to complete this action in the admin panel. (It is possible to transfer a large quantity of inventory using Application Programming Interfaces (APIs), but many admin users are not familiar with APIs [see the REST API Reference]).

You make a mass transfer by opening the Manage Stocks page (Admin > Stores > Manage Stocks), and choosing Mass Transfer from the Actions menu.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-mass-action1.png)
:--:
*Mass Action Transfer*

###  Single Source and Multisource Modes

Whether the system works in single source or multisource mode depends on how many active sources there are. If there is more than one active source, then the system is in multisource mode.

Whether the system is in single source or multisource mode affects the functionality of the Product and Shipping pages. In single-source mode you see the standard pages, without multisource functionality. In multisource mode, the Product pages add source item management items.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop.png)
:--:
*Product Assign Sources Drag and Drop Grid*


You have these functions available in the Manage Stocks grid:

* Mass action Delete
* Pagination
* Filter source data
* Save and load data views
* Search by keyword

To delete Stocks, do the following:

From the Manage Stock grid, edit a stock, and click Delete in the header.
  * If stock has no Sales Channels assigned, stock is deleted
  * If stock has Sales Channels assigned, you are told that "Stock has at least one sales channel and could not be deleted."
  * If stock being edited is Default Stock, you are told that "Default Stock could not be deleted."

* From the grid using mass action
  * Select one or more Stocks
  * Choose Delete from the Actions menu.
    * If stock(s) has no Sales Channels assigned, stock is deleted
    * If stock(s) has Sales Channels assigned, you get "Stock has at least one sale channel and could not be deleted."
    * If Default Stock is selected for Delete mass action, you get "Default Stock could not be deleted."

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-manage-stock.png)
:--:
*Manage Stock*

You can use Mass Action to delete Sources.

On the Manage Sources grid
* Edit a source, and click Delete in the header.
  * Source is deleted
  * If the Source being edited is a Default Source, you get the "Default Source could not be deleted" message.
* From the grid using mass action:
  * Select one or more Sources
  * Use Delete mass action
    * Sources are deleted
    * If Default Source is selected for Delete mass action, you get the "Default Source could not be deleted" message.