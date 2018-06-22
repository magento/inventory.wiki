Before assigning products to your source location(s), you need [Stock](https://github.com/magento-engcom/msi/wiki/Create-Stock) and [Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources). By default, you start with a Default Source and Stock. We recommend adding sources prior to assigning your products. In order to sell products through your website, you must have the source, such as a warehouse, assigned to the stock.

For basic information about working with products in Magento, see the [Magento User Guide](https://docs.magento.com/m2/ce/user_guide/catalog/product-types.html).

Assign products to your sources through the Magento Admin or in bulk. You can edit products to modify the Source and inventory quantity.  the default Source for products from the product edit page, and update the quantity on the same Sources grid on that page. You can see the new source and quantity in the Default Source row in the Sources section of the product when you save it.

* [Single and Multi Source Modes](#single-and-multi-source-modes)
* [Assigning Products to Sources in the Admin](#assigning-products-to-sources-in-the-admin)
* [Modifying Quantities and Notifications in the Admin](#modifying-quantities-and-notifications-in-the-admin)
* [Transferring Quantity between Sources for a Product](#transferring-quantity-between-sources-for-a-product)
* [Export - Import for Product Updates](#export---import-for-product-updates) - Recommended for bulk updates
<!-- * [Mass Action Tool](#mass-action-tool) -->

## Configure Inventory Defaults

For full details on inventory configurations, see [Global Settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings).

Prior to allocating inventory to sources, you may want to consider your threshold notification configurations. These amounts are deducted from the available quantity to provide the total salable quantity.

The following configurations are available through the Magento Admin.

* **Only X left Threshold** - Set the stock quantity to send a notification that the product stock is nearing out of stock. The system default is 0.
* **Out-of-Stock Threshold** - Sets the stock quantity to consider a product as out of stock.
* **Notify for Quantity Below** - Sets the stock quantity to send a notification of low stock for a product. You can override this amount per product through Assigned Sources.

To modify these settings:

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Configuration**.

2. Select the **Store View** to edit:

    * To change all settings across all websites and stores, from the **Store View**, select Default Config.
    * To change a specific website, select the website from the list.

        **Note:** You can only modify the **Only X left** per website.

3. Tap **Catalog**. Then choose **Catalog** and **Inventory**.

4. Under **Stock Options**, locate the **Only X left** threshold. Click off the **Use Default** checkbox. Enter an amount to notify when only X amount are left in inventory.

5. Under **Product Stock Options**, locate the **Out-of-Stock Threshold**. Click off the **Use Default** checkbox. Enter a product amount for setting the product out-of-stock for stores.

6. Under **Product Stock Options**, locate the **Notify for Quantity Below**. Click off the **Use Default** checkbox. Enter a product amount for sending a notification of low stock for products.

    **Note:** This can be overridden through each product in the Assigned Sources section.

7. Tap **Save Config**.

For details, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/configuration/catalog/inventory.html).

##  Single and Multi Source Modes

When first accessing MSI, all products are assigned to the Default Source by default. For Single Source merchants, you do not need to modify the source. Multi Source merchants may want to modify product assigned sources and update quantities per source. All merchants can configure inventory settings at the product and global level, including quantities, threshold settings, and so on. 

Before allocating product inventory with sources, keep in mind a couple differences you will see in the Magento Admin interface when working with a Single or Multi Source mode. When you create an additional source beyond the default, MSI enters Multi Source mode. The system runs in a Single or Multi Source mode depending on the number of active sources in the Magento Admin.

Configurations with one source do not need to prioritize or manage salable products across multiple sources. If you have a single warehouse, you should only edit the Default Source. If you created additional sources and only have one warehouse, edit and disable the additional sources.

The Product and Shipping pages provide additional options for Multi Source mode stores. See the following for those additional features and differences.

* **Quantity per Source** - On the Products page, each product displays the inventory per source, based on available inventory regardless of thresholds and source assignments.

* **Assign Sources for Products** - When editing products, an Assign Sources section displays to assign inventory per source.  Currently, only Simple, Configurable, Virtual, and Downloadable products support multi-sourcing.  Bundle and Grouped products can be created and managed with only the default source and stock.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-edit-product-multisource-setting.png)
    :--:
    *Assign Sources Grid Present on Edit Product Page when System Is in Multisource Mode*

* **Source Selection for Shipments** - This page allows you to rerun the SSA or override source selections for fulfilling an order.

## Assigning Products to Sources in the Admin

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-products.png)
    :--:
    *Products Page*

2. Select a product to edit. Scroll down the page to the **Sources** area.
    This section allows you to modify the source, update inventory quantities, and more.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-advanced-inv.png)
    :--:
    *Sources Area of Edit Product Page*

3. To add a source, tap **Assign Sources**. The **Assign Sources** page displays.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources2.png)
    :--:
    *Assign Sources Page*

4. Browse or search for a source you want to add. Click the checkbox next to the source(s) you want to add for the product.

5. Tap **Done** to save.

6. See the next section to review and update the quantity of inventory at each source.

## Modifying Quantities and Notifications in the Admin

1. If the product page is not open, on the Admin sidebar, tap **Catalog**. Then, choose **Products**. Select a product to edit. and scroll down the page to the **Sources** area.

2. To change the available quantity of product per source, update the **Qty** field.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-advanced-inv.png)
    :--:
    *Quantity per Source*

3. To send a notification for inventory quantities, do one of the following:

    * To configure a specific amount, enter an inventory amount for **Notify Quantity** and leave the checkbox unchecked.
    * To use the system default, tap **Notify Quantity Use default**. The default is set in the **Notify for Quantity Below** in the [**Advanced Inventory** page](https://docs.magento.com/m2/ee/user_guide/catalog/inventory.html).

4. To hide a source's inventory from shipments without removing the source, select **Out of Stock** for **Source Item Status**. The SSA and shipment options only access sources listed as **In Stock** with available inventory quantity.

5. To save, in the upper-right corner, tap **Save** or **Save and Close**.

## Transferring Quantity between Sources for a Product

To transfer stock between sources, complete any physical movement of those goods. When ready, you can modify the amounts through the Magento Admin.

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

2. Select a product to edit. and scroll down the page to the **Sources** area.

3. If you need to add another source, tap **Assign Source**. Locate and add the source(s).

4. For the source you are removing the inventory from, deduct the amount from the **Qty** field.

5. For the source receiving the new stock, add the amount to the **Qty** field.

6. To save, in the upper-right corner, tap **Save** or **Save and Close**.

## Export - Import for Product Updates

For catalogs with a large amount of products, you may want to use the Export and Import features of Magento. MSI expands by allowing you to export and import products by source. For example, you can export products for a source in Germany without affecting product information for sources in France, England, or the US.

For information on basic Magento Import-Export functionality, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/system/data-transfer.html).

The export-import file include the following information according to source:

* `source_code`- The code for sources in Magento. You will see a row for each source and SKU.
* `sku` - The SKU for the product in Magento. The SKU must match a product in your store to properly update MSI data.
* `status` - 0 for Out of Stock. 1 for In Stock. This value must be 1 to purchase stock from this source.
* `quantity` - The total amount of inventory available for this SKU and source.

Use this option to quickly update multiple products and assigned sources to update and correct any inaccuracies in inventory records rather than one at a time through the application interface. For a base file, export first and update as needed.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-import-export-data.png)
:--:
*Import-Export Data*

### Export Source Product data

1. On the Admin sidebar, tap **System**. Under Data Transfer, choose **Export**.

2. From the **Entity Type** drop-down menu, select **Stock Sources**. The export only extracts data for products with a SKU.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-export-stock-sources.png)
    :--:
    *Export Stock Sources*

3. To filter the exported products for a specific source, scroll to the **Entity Attributes**. For **source_code**, enter the code for the source in the filter field.

4. Tap **Continue**. The file generates and downloads to open and edit.

###  Modifying Source Assignment and Quantity During Import

1. On the Admin sidebar, tap **System**. Under Data Transfer, choose **Import**.

2. From the **Entity Type** drop-down menu, select **Stock Sources**.

3. Select configurations for the **Import Behavior**.

4. Select the .csv file to import.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-import.png)
    :--:
    *Import Page*

5. Tap **Check Data** and complete the import.
https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/mass_assign.gif

<!-- https://github.com/magento-engcom/msi/issues/863 for details and updates

## Mass Action Tool

You can use the use the Mass Action tool when you want to update the inventory for multiple products. This is helpful for adding new inventory or transferring inventory between sources without editing each product individually or using import/export options.]

The actions include:

* Assign Inventory Source - Add sources to the products. This does not modify the quantity assigned to those sources.
* Unassign Inventory Source - Remove sources from the products. Any inventory quantity assigned to that source is no longer available.
* Transfer Inventory

Also, if you need to transfer a large quantity of products, mass action is the only way to complete this action in the admin panel. (It is possible to transfer a large quantity of inventory using Application Programming Interfaces (APIs), but many admin users are not familiar with APIs [see the REST API Reference]).

### Mass Assign Sources 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/mass_assign.gif)
:--:
*Mass Assign Sources*

1. On the Admin sidebar, tap Catalog. Then choose Products.

2. Select the products you want to add sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Assign Inventory Source**. Tap **OK to** verify the Mass Action tool.

4. Select the sources you want to add to the product. 

5. Tap **Assign Sources**. The sources are added to the products. 


### Mass Unassign Sources 

1. On the Admin sidebar, tap **Catalog**. Then choose **Products**.

2. Select the products you want remove from sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Unassign Inventory Source**. Tap **OK** to verify the Mass Action tool.

4. Select the sources you want to add to the product. 

5. Tap **Unassign Sources**. The sources are added to the products. 

### Mass Transfer Quantities
Notes from story:

    This option is used to transfer some or all of the inventory from the selected products to a specified source. After 'Transfer Inventory' is selected, the user must be prompted for the name of the Source they want to transfer inventory quantity to using a drop-down list of available sources.
    A second option is also presented to the user: 'From Default Source Only'. This option should be a checkbox.
    If the 'From Default Source Only' option is NOT selected, all inventory quantity (aggregate across all sources for each product) for each selected product should be assigned to the specified source. It should remain assigned to any existing sources, but the quantity should be zero to reflect the inventory transfer took place.
    If the 'From Default Source Only' option is selected, all inventory quantity on the Default Source only for each selected product should be assigned to the specified source. It should remain assigned to any existing sources. The quantity on the Default Source should be zero to reflect the inventory transfer took place.

-->

<!-- Here are the sources in a Magento instance with only three sources, and only one source is set to enabled.  This would set the system to single source mode:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-manage-sources-enabled2.png)
:--:
*Only One Enabled Source*

Here are the same three sources set to enabled:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-manage-sources-enabled.png)
:--:
*Enabled Sources*

This would set the system to multisource mode.

You set a source as active or inactive by tapping its Enable button to Yes or No in its edit page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-edit-source-enable.png)
:--:
*Enable Source Button*
-->
