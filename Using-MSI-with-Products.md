The following information describes the special configurations to consider when implementing MSI with products.

For basic information about working with products in Magento, see the Products documentation (Catalog > Products in the Magento User Guide) that describes how to create and maintain stocks of products.  

# Default Source and Stock and Custom Sources and Stocks
In order to sell products, or stock, from your website, you must have the stock assigned to the source, such as a warehouse, that the stock comes from.

As described in the Assign Stock to Sites part of this chapter, new stock is created by default when you create a new website, and you can then assign that stock (and any other stock) to any of multiple websites if you have a multisite installation. 

The remainder of this section describes how you can update the default Source for products from the product edit page, and update the quantity of stock on the same Sources grid. You can see the new source and quantity under Default Source in the Sources section of the product when you save it.

Specifically, these subjects are described:

* Assigning Products to Sources
* Modifying Quantity for Products by Source
* Transferring Quantity between Sources for a Product
* Modify Other Settings by Source for a Product
* Modifying Source Assignment and Quantity During Import
* Exporting Source Information
* Description of Why & How for Mass Action

# Assigning Products to Sources
To assign products to sources, open the Products page by tapping Catalog on the Admin menu and then choosing Products. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-products.png)
:--:
*Products Page*

Then open the Edit Product page for the particular product you want by clicking Edit in the Action column for that product. The Edit Product page opens.  Scroll down the Edit Product page to the Sources area.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Sources Area of Edit Product Page*

To assign a source to the product, tap the Assign Sources button, and the Assign Sources page opens.  

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources2.png)
:--:
*Assign Sources Page*

Assign a source by tapping the checkbox next to the source you want.  Then tap the Done button, the Assign Sources page closes, and you are returned to the Edit Product page. There you can see the new sources assigned to the product.  

# Modifying Quantity for Products by Source

If you aren't on the Edit Product page already, go to Admin > Catalog > Products, and the Products page opens. There click Edit for the product in the Action column of the table, and the Edit Product page opens. 

To change the quantity of product in stock, change the number in the Qty field for the source.  

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Assigned Sources*

When you are done, tap the Save button.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-edit-product-save-button.png)
:--:
*Edit Product Save Button*

# Transferring Quantity between Sources for a Product
To transfer stock between sources, go to the Sources area of the Edit Product page, tap the Assign Sources button, and assign to the product the sources between which you want to transfer stock.  Then return to the Sources area of the Edit Product page and change the numbers as necessary in the Qty column. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Multiple Sources Available to Transfer Stock*

# Modify Other Settings by Source for a Product
You can also adjust other settings in the Assign Sources grid. These include the Source Item Status, the Notify Quantity, and whether to use the default setting for notification.  

Source Item Status: This is either In Stock or Out of Stock.

Notify Quantity: The number of items left in stock before notifications are sent warning of low remainder. 

Notify Quantity Use Default: If the checkbox is checked, then the system uses the default, which is set in the Advanced Inventory page. 

See the Notification section of this chapter for more about configuring product notifications. 

For general information about notifications, see Getting Started > Basic Configuration > Store Admin > Message Inbox in the Magento User Guide.

# Modifying Source Assignment and Quantity During Import
For general information about importing data into Magento, see Operations > System > Data Transfer > Import in the Magento User Guide.

You make imports on the Import page. To open the Import page, tap System on the Admin panel, then under Data Transfer choose Import.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-import.png)
:--:
*Import Page*

When making an import with MSI, the source_code and quantity columns in the input file enable you to describe the source assignment and quantity of your stock. You can allso export the same type of information as needed. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-import-export-data.png)
:--:
*Import-Export Data*

# Exporting Source Information

To open the Export page, tap System on the Admin panel, then under Data Transfer choose Export.

To specifically export source information, choose Stock Sources from the Entity Type menu.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-export-stock-sources.png)
:--:
*Export Stock Sources*

For general information about exporting data from Magento, see Operations > System > Data Transfer > Export in the Magento User Guide.  

# Description of Why & How for Mass Action

## Single-Stock and Multi-Stock Modes

Admin user Manages stocks in Manage Stocks grid

* Mass action: Delete
* Pagination
* Filter source data
* Save and load data views
* Search by keyword

Admin user deletes Stocks

* From the Manage Stock grid
* Edit a stock, click Delete in the header (this feature is not yet implemented)
  * If stock has no Sales Channels assigned, stock is deleted
  * If stock has Sales Channels assigned, "Stock has at least one sale channel and could not be deleted."
  * If stock being edited is Default Stock, "Default Stock could not be deleted."
* From the grid using mass action
  * Select one or more Stocks
  * Use Delete mass action
    * If stock(s) has no Sales Channels assigned, stock is deleted
    * If stock(s) has Sales Channels assigned, "Stock has at least one sale channel and could not be deleted."
    * If Default Stock is selected for Delete mass action, "Default Stock could not be deleted."

Admin user deletes Sources

* From the Manage Sources grid
* Edit a source, click Delete in the header (this feature is not yet implemented)
  * Source is deleted
  * If source being edited is Default Source, "Default Source could not be deleted."
* From the grid using mass action (this feature is not yet implemented)
  * Select one or more Sources
  * Use Delete mass action
    * Source(s) is deleted
    * If Default Source is selected for Delete mass action, "Default Source could not be deleted."