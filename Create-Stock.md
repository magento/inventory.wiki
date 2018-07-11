Stocks map your sources to sales channels, providing a direct link to salable quantities and inventories. As orders come in from a sales channel, this stock provides the sources for aggregating inventory amounts for all requested products. 

* **Sales Channel Support** - Sales channels currently include websites out-of-the-box. You can extend sales channels to include custom options like B2B customers groups and store views. Each sales channel can only have a single stock assigned to it. A single stock can be assigned to multiple websites.
* **Map to Sources** - Each stock can have one or more enabled or disabled sources assigned, calculating the virtual aggregated inventory per product.
* **Priority Order Fulfillment** - The out-of-the-box Priority algorithm for the Source Selection Algorithm uses the stock's source list from top-to-bottom when fulfilling orders.

All stores start with a Default Stock that must be enabled:

* It is used when adding MSI, automatically assigning products to the default source and stock for immediate access to inventory management.
* You cannot add additional sources beyond the Default Source to this stock. 
* It is required and used by Single Source merchants, Bundle products, and Grouped products. 

For Multi Source merchants, create and configure stocks as needed to best fit your stores and order fulfillment. When you assign new stock to a sales channel, any pre-existing stock in that sales channel becomes unassigned.

For an overview of features, see [MSI features and processes](https://github.com/magento-engcom/msi/wiki/MSI-features-and-processes).

## Stocks and Merchant Types

If you are a Single Source merchant, meaning you have a single source fulfilling orders to multiple sales channels, you can edit the Default Stock. Assign your sales channels to this stock. 

If you are a Multi Source merchant, meaning you have one or more sales channels with one or more sources fulfilling orders, create new stocks as needed. Each sales channel can only be assigned to one stock, with one or more sources as needed. You can edit the Default Stock or leave it alone.

## Creating New Stock

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Manage Stocks**.

2. In the upper-right corner, tap **Add New Stock**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-stock.png)
:--:
*New Stock Page*

2. (Required) Enter a unique **Name** for the stock.

3. In **Sales Channels**, assign the stock to one or more listed sales channels. Out-of-the-box, it lists all Magento websites. You can select multiple websites. 

    **Important:** If you select a website or sales channel assigned to another stock, it will be unassigned from that stock to this one.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-sales-channels.png)
:--:
*Assign Sales Channel*

4. In **Sources**, click **Assign Sources** to add a source to this stock.

5. On the **Assign Sources** page, click the checkboxes for the sources you want to apply to the new stock. Click **Done** to add.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) You can assign enabled and disabled sources to your stocks. If disabled, the source is skipped by the SSA when aggregating virtual quantities and determining shipments.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources2.png)
:--:
*Assign Sources*

6. Set the prioritization of the sources in the **Assigned Sources** grid. 

    The topmost source has top priority for inventory and fulfillment. Drag-and-drop to modify the source priority. 

7. When done, tap **Save & Continue** or **Save & Close** to return to the **Manage Stock** page.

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
