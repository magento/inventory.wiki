When first accessing MSI, all products and quantities are assigned to the Default Source. Single and Multi Source merchants can update sources, inventory quantities, and thresholds per supported product. 

* Single Source merchants can update product quantities for the Default Source; this is the total amount of products available for sale. 
* Multi Source merchants can assign multiple sources and quantities per product. We recommend having [Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources) added prior to setting inventory amounts.

You have a few options when updating these totals:

* **Per Product in Admin** - One-by-one, edit or create a product, [assign sources](#assigning-products-to-sources-in-the-admin), and [set quantities](#modifying-quantities-and-notifications-in-the-admin). 
* [**Import and Export Tool**](https://github.com/magento-engcom/msi/wiki/MSI-Import-and-Export-Product-Data) - Export a CSV of MSI product data, updating information per source and SKU, and importing to update. 
* **Mass Action Tool** - Available in a later release, you will be able to mass assign and unassign sources to products and transfer inventory through the Magento Admin. For now, you can manually [transfer product quantities between sources](#transferring-product-inventory-between-sources). <!-- * [Mass Action Tool](#mass-action-tool) -->

For information on supported product types, see [Magento product types](#magento-product-types).

## Magento product types

MSI supports inventory and order management for all product types in Magento. The options and requirements may differ per product type. Consider the following when planning sources, stocks, and inventory configurations.  

| Product Type | Multi-Source | Source and Stock | Order Fulfillment and SSA |
| :------------- | :----------  | :------------- | :------------- | 
| Simple  | Yes | Default Source, Default Stock, and custom | Supports automatic SSA at checkout and shipping, rerun SSA and source overrides when shipping |
| Configurable | Yes |  Default Source, Default Stock, and custom | Supports automatic SSA at checkout and shipping, rerun SSA and source overrides when shipping |
| Virtual/Downloadable   | Yes |  Default Source, Default Stock, and custom | Supports automatic SSA at checkout and shipping, rerun SSA and source overrides when shipping |
| Bundle   | No | Default Source, Default Stock only | Supports automatic SSA at checkout and shipping |
| Grouped   | No | Default Source, Default Stock only | Supports automatic SSA at checkout and shipping |

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) In MSI Beta 1.0.0, Bundle and Grouped products do not support multi-sourcing, supporting only assignment to the Default Source and Stock. Multi-sourcing will be supported in a later release.

For information creating products, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/product-create.html).

## Configure inventory defaults

All merchants can configure inventory settings at the product and global level, including quantities, threshold settings, and so on. For full details on inventory configurations, see [Global Settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings). For detailed information on backorders, see [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders).

Prior to allocating inventory to sources, you may want to consider your threshold notification configurations. These amounts are deducted from the available quantity to provide the total salable quantity.

The following configurations are available through the Magento Admin.

* **Only X left Threshold** - Set the stock quantity to send a notification that the product stock is nearing out of stock. The system default is 0.
* **Out-of-Stock Threshold** - Sets the stock quantity to consider a product as out of stock.
* **Notify for Quantity Below** - Sets the stock quantity to send a notification of low stock for a product. You can override this amount per product through Assigned Sources.

## Assigning products to sources in the Admin

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-products.png)
    :--:
    *Products Page*

2. Select a product to edit. Scroll down the page to the **Sources** area. This section allows you to modify the source, update inventory quantities, and more.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) Currently, only Simple, Configurable, Virtual, and Downloadable products support multiple sources.  Bundle and Grouped products can be created and managed with only the Default Source and Stock.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-product-sources-before.png)
    :--:
    *Sources Area of Edit Product Page*

3. To add a source, tap **Assign Sources**. The **Assign Sources** page displays.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources2.png)
    :--:
    *Assign Sources Page*

4. Browse or search for a source you want to add. Click the checkbox next to the source(s) you want to add for the product.

5. Tap **Done** to save. See the next section to review and update the quantity of inventory at each source.

## Modifying quantities and notifications in the Admin

To modify quantity and notifications:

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

After updating amounts, each product displays the inventory quantity (total available for sale) and salable inventory (quantity minus threshold amounts). 

Single Source merchants see normal columns and content per product.

Multi Source merchants see a **Quantity per Source** column with inventory amounts per source and a  **Salable Quantity** column with aggregated totals per stock. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-qty-source.png)
:--:
*Quantity per Source*

## Transferring product inventory between sources

To transfer stock between sources, complete any physical movement of those goods. When ready, you can modify the amounts through the Magento Admin. The Mass Action Tool will include product stock transfer features in a later release. <!-- https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1404 -->

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

2. Select a product to edit. Scroll down the product page to the **Sources** area.

3. If you need to add another source, tap **Assign Source**. Locate and add the source(s). The list of assigned sources does not affect the priority used by SSA for order fulfillment.

4. Update the product quantities per source:

    * For the source you are removing the inventory from, deduct the amount from the **Qty** field.
    * For the source receiving the new stock, add the amount to the **Qty** field.

6. To save, in the upper-right corner, tap **Save** or **Save and Close**.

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
