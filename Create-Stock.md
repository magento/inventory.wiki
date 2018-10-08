![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) This guide provides merchant information on Magento Multi Source Inventory (MSI) features and project. This information is in-progress and supports all MSI development.

***

Stocks map your sources to sales channels, providing a direct link to salable quantities and inventories. As orders come in from a sales channel, this stock provides the sources for aggregating inventory amounts for all requested products.

* **Sales Channel Support** - Sales channels currently include websites out-of-the-box. You can extend sales channels to include custom options like B2B customers groups and store views. Each sales channel can only have a single stock assigned to it. A single stock can be assigned to multiple websites.
* **Map to Sources** - Each stock can have one or more enabled or disabled sources assigned, calculating the virtual aggregated inventory per product.
* **Priority Order Fulfillment** - The out-of-the-box Priority algorithm for the Source Selection Algorithm uses the stock's source list from top-to-bottom when fulfilling orders.

All stores start with a Default Stock that must be enabled:

* It is added to all products when installing or upgrading to MSI, automatically assigning products to the default source and stock for immediate access to inventory management.
* You cannot add additional sources beyond the Default Source to this stock.
* It is required and used by Single Source merchants, Bundle products, and Grouped products.

For Multi Source merchants, create and configure stocks as needed to best fit your stores and order fulfillment. When you assign new stock to a sales channel, any pre-existing stock in that sales channel becomes unassigned.

For an overview of features, see [MSI features and processes](https://github.com/magento-engcom/msi/wiki/MSI-features-and-processes).

## Stocks and Merchant Types

If you are a Single Source merchant, meaning you have a single source fulfilling orders to multiple sales channels, you can edit the Default Stock. Assign your sales channels to this stock.

If you are a Multi Source merchant, meaning you have one or more sales channels with one or more sources fulfilling orders, create new stocks as needed. Each sales channel can only be assigned to one stock, with one or more sources as needed. You can edit the Default Stock or leave it alone.

## Creating New Stock

1. On the Admin sidebar, tap **Stores**. Then under Inventory, choose **Stocks**.

   ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-manage-stock.png)
   :--:
   *Stock Page* 

2. In the upper-right corner, tap **Add New Stock**.

   <!-- ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-stock.png)
   :--:
   *New Stock Page* -->
   ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/stores-inventory-stock-new.png)
   :--:
   *New Stock Page* 

3. (Required) Enter a unique **Name** for the stock.

4. In **Sales Channels**, assign the stock to one or more listed sales channels. Out-of-the-box, it lists all Magento websites. You can select multiple websites.

    * If you select a website or sales channel assigned to another stock, it will be unassigned from that stock to this one.
    * Any Sales Channels not assigned to a custom stock are assigned to the Default Stock.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-sales-channels.png)
    :--:
    *Assign Sales Channel*

5. In **Sources**, click **Assign Sources** to add a source to this stock.

6. On the **Assign Sources** page, click the checkboxes for the sources you want to apply to the new stock. Click **Done** to add.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) You can assign enabled and disabled sources to your stocks. If disabled, the source is skipped by the SSA when aggregating virtual quantities and determining shipments.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources2.png)
    :--:
    *Assign Sources*

7. Set the prioritization of the sources in the **Assigned Sources** grid.

    The topmost source has top priority for inventory and fulfillment. Drag-and-drop to modify the source priority.

<!-- 7. Under **Configuration**, set optional configurations for the stock. These settings affect all assigned sources and corresponding products. The following are notable settings. For a description of configurations, see [Global and Product  Settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings).

    * To use Magento inventory management, ensure **Manage Stock** is set to Yes.

    * For the Out-of-Stock Threshold, clear the **Use system value** checkbox and enter a product amount.

        * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
        * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory.

    * For the **Notify for Quantity Below**, clear the **Use system value** checkbox and enter a product amount for sending a notification of low stock for products. This amount is subtracted from the Salable Quantity if Backorders is disabled.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-stock-configuration.png)
    :--:
    *Stock Configuration* -->

8. Save your work:

    *  To save your work and continue editing, tap **Save & Continue**.
    *  To save your work and return to the Manage Sources page, click the down arrow and choose **Save & Close**.
    *  To save your work on the current source record and enter a new source, choose **Save & New**.

## Assigned Sources and Priorities
After adding sources to the stock, arrange those sources from top-to-bottom in priority for fulfilling orders. The Source Selection Algorithm (SSA) provides an algorithm Priority using this order when determining shipment and inventory deductions.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) The source priority on stocks does not influence [assigned sources](https://github.com/magento-engcom/msi/wiki/Assign-Inventory-and-Product-Notifications) when editing product inventories.

In this example, the UK Stock has sources assigned out of order for a store and two warehouses in London and a warehouse in Berlin.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-drag-n-drop.png)
:--:
*Initial Sources Added to the Stock*

The merchant prefers to have shipments prioritized from the larger Berlin warehouse, then the London warehouse, the London overflow location, and finally the storefront in London. To reorder, the entries are dragged and dropped in order.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-drag-n-drop2.png)
:--:
*Updated Source Priority for the Stock*

## Manage stock

Stock may be deleted and modified as needed in Magento. Stocks may not be disabled, but any sales channels and sources can be reassigned as needed.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) When modifying or removing stocks, we strongly recommend processing orders and shipments that may depend on specific sources.

### Delete stock

**Important:** Deleting a stock can affect salable quantities and unprocessed orders for a sales channel. If you continue using a sales channel, please add the sales channel to another existing or new stock.

1. On the Admin sidebar, tap **Stores**. Then under Inventory, choose **Stocks**.

2. Select one or more stocks you want to delete. Browse or search and select those checkboxes.

3. From the **Actions** drop-down menu, select **Delete**.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-stock-delete1.png)
    :--:
    *Select and delete stock*

4. A verification displays. Tap **OK**. The stock is deleted and any assigned sales channels are unmapped.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-stock-delete2.png)
    :--:
    *Verify deletion*

### Modify stock

You can edit a stock changing the name, associated sales channels, and the assigned sources. If editing your Default Stock, you can only add or remove sales channels.

If moving sales channels between stocks, we recommend completing any open orders and shipments that may need access to the assigned sources.

If you add a sales channel already associated with another stock, it is unassigned from the previous stock. This will affect the available, mapped sources and inventory salable quantities for the sales channel. For example, moving a sales channel from a US Stock to a UK Stock may have different sources for all inventory.

If you unassign a sales channel without adding it to another custom stock, it will be assigned to the Default Stock.

1. On the Admin sidebar, tap **Stores**. Then under Inventory, choose **Stocks**.

2. Select **Edit** for a stock.

3. To add or remove sales channels, only select the Sales Channels you want associated with this stock.

4. To add a source, tap **Assign Source** and select one or more sources. To remove a source, tap ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-delete-icon.png).
