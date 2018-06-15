After you [create your sources](https://github.com/magento-engcom/msi/wiki/Create-Sources), you can create stock. Stock provides a virtual aggregated amount of inventory for your sources connected to sales channels:

* Sales channels currently offer websites. 
* Each sales channel can only have a single stock assigned to it, and a single stock can be assigned to multiple websites. 
* When you assign new stock to a sales channel, any pre-existing stock in that sales channel becomes unassigned. 

With a multisite configuration, you can tailor the stocks based on geography. For example, if you have a website targeted to a Swiss base of customers, you can fulfill that website from a Swiss warehouse, while feeding an American website with products from an American warehouse.   

For new installations, you start with a Default Stock. We recommend creating new stock as needed for your sales channels and sources. When you add a new website, MSI automatically creates a new stock. Review and manage your stocks for the new site when you create it.

## Creating New Stock

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Manage Stocks**. 

2. In the upper-right corner, tap **Add New Stock**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-new-stock.png) 
:--:
*New Stock Page*

2. (Required) Enter a unique **Name** for the stock. 

3. In **Sales Channels**, assign the stock to one or more listed websites.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-sales-channels.png)

4. In **Sources**, click **Assign Sources** to add a source to this stock. 

5. On the **Assign Sources** page, click the checkboxes for the sources you want to apply to the new stock. Click **Done** to add.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources2.png)
:--:
*Assign Sources Page* 

6. Set the prioritization of the sources in the **Assigned Sources** grid. The topmost source has top priority for inventory and fulfillment. Drag-and-drop to modify the source priority. This priority is used by the Source Selection by Priority Algorithm uses.

7. When done, tap **Save & Continue** to return to the Manage Stock page.

## Assigned Sources
The following image shows four sources assigned to Stock1. The Assign Sources Algorithm tries to fulfill the order using Default first, then Test1, Test2, and Test3.

**Note:** The Assigned Sources priority only affects the stock. It does not influence the Assigned Sources on the per products (which are ordered by when they are added). 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop.png)
:--:
*Changing Source Selection Algorithm Priority on the New Stock Page*

To move a source up or down, click the drag handle on the left and drag the source's rectangle.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop2.png)
:--:
*Changed Priority of Sources on New Stock Page*