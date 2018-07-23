<!-- https://github.com/magento-engcom/msi/issues/863 for details and updates -->
![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) These features are "in development." Steps and screenshots will change as we continue development. The features are not available in MSI Beta 1.0.0.

Updating per July 20 demo.

***

You can use the use the Mass Action tool to make quick updates across multiple products. This is helpful for transferring inventory between sources and removing a source without editing each product individually.

* [Assign product sources](#assign-product-sources) - Add sources to multiple products.
* [Transfer Inventory](#transfer-inventory) - Move all quantities of products from one source to another for Multi Source merchants.
* [Unassign product sources](#unassign-product-sources) - Remove sources from the products. Any inventory quantity assigned to that source is no longer available.
<!-- Also, if you need to transfer a large quantity of products, mass action is the only way to complete this action in the admin panel. (It is possible to transfer a large quantity of inventory using Application Programming Interfaces (APIs), but many admin users are not familiar with APIs [see the REST API Reference]). -->

## Assign product sources 

You may need to add multiple sources to your products to indicate the locations will support inventory. For example, if you are adding new products to your warehouses and stores or adding an entirely new location, you may want to add those sources to multiple products in your catalog. 

After adding new sources, you can add inventory quantities per product or for multiple products using the import feature. See [MSI Import and Export Product Data](https://github.com/magento-engcom/msi/wiki/MSI-Import-and-Export-Product-Data) for details.

1. On the Admin sidebar, tap **Catalog**. Then choose **Products**.

2. Select the products you want to modify sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Assign Inventory Source**. Tap **OK** to verify the Mass Action tool.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-select.gif)
    :--:
    *Select products and assign sources*

4. Select a source from a drop-down list to add to sources.

5. Tap **Assign Sources**. The sources are added to the products.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-bulk.png)
    :--:
    *Select products and assign sources*

The sources are added to the products with an inventory quantity of 0. You can add inventory amounts as available per source.

## Transfer inventory to source

Depending on your business needs and status of location, Multi Source merchants may need to transfer product inventory from one source location to another. For example, you may be closing a warehouse location or no longer ship specific products from a location, moving all operations for those products to a new location. 

This option allows you to select one or more products, the origin source to transfer inventory, and the destination source to receive quantities:

* Only inventory quantities for the selected source are moved.
* If a product does not have that source, it is skipped.
* All product inventory for the source is moved.

After transfer, use the [Unassign Source](#unassign-product-sources) feature if you want to remove those sources from the products.

To transfer inventory:

1. On the Admin sidebar, tap **Catalog**. Then choose **Products**.

2. Select products you want to transfer inventory. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Transfer Inventory**. Tap **OK** to verify the Mass Action tool.

4. Select the origin source to transfer products to a new destination. Tap **Continue**. 

5. Select the destination source to transfer products to a new destination. Tap **Transfer**. All product quantities are deducted from the origin source and added to the destination source. The Quantity and Salable Quantity automatically update.

6. Recommended, use the [Unassign Source](#unassign-product-sources) feature to remove those unused sources from those products.
<!--     This option is used to transfer some or all of the inventory from the selected products to a specified source. After 'Transfer Inventory' is selected, the user must be prompted for the name of the Source they want to transfer inventory quantity to using a drop-down list of available sources.
    A second option is also presented to the user: 'From Default Source Only'. This option should be a checkbox.
    If the 'From Default Source Only' option is NOT selected, all inventory quantity (aggregate across all sources for each product) for each selected product should be assigned to the specified source. It should remain assigned to any existing sources, but the quantity should be zero to reflect the inventory transfer took place.
    If the 'From Default Source Only' option is selected, all inventory quantity on the Default Source only for each selected product should be assigned to the specified source. It should remain assigned to any existing sources. The quantity on the Default Source should be zero to reflect the inventory transfer took place. -->

## Unassign product sources 

When unassigning a source from a product, you are indicating the product will no longer be stocked at that location. This process will completely clear all inventory data for source currently assigned to the product. If you need to move the existing inventory to a new location, consider using the [Transfer inventory](#transfer-inventory) option. 

**Important:** When you unassign a source from a product, all source data including inventory amounts is removed from that product. This can affect salable quantities and reservations for unprocessed orders. After checkout and before shipment, all product quantities in the order have associated reservations. If you unassign a source, you can cause issues with reservations and processing orders. 

We strongly recommend completing all orders and shipments for those products prior to removing the source. 

1. On the Admin sidebar, tap **Catalog**. Then choose **Products**.

2. Select the products you want to modify sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Unassign Inventory Source**. Tap **OK** to verify the Mass Action tool.

4. Select the source you want to remove from the products. 

5. Tap **Unassign Sources**. An alert displays that unassigning will remove all specific source and quantity data from the product.

6. To complete, click **Unassign** (option may have another name in UI).