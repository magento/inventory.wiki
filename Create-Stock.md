After you create your sources, you need to create the stocks of products you will be offering on your website or sites, and assign the sources to the product stock they will be supplying. 

## Creating New Stock

You create new stock on the New Stock page.

1. To open the New Stock page, tap Stores on the Admin menu, choose Manage Stocks under Settings, and then tap Add New Stock.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-new-stock.png) 
:--:
*New Stock Page*

2. First, assign a unique name to this stock in the General area. 

3. Sales Channels

    In this area you assign stock to sales channels.  Currently, most sales channels are websites. Choose one of the websites in the Websites menu to carry this stock.

    You can assign stock to any of multiple websites if you have a multisite installation; this is part of the built-in Sales Channels functionality. Sales channels can be your websites or the sites of other retailers or social sites.

    With a multisite configuration, you can tailor the stocks based upon geography.  For example, if you have a website targeted to a Swiss base of customers, you can fulfill that website from a Swiss warehouse, while feeding an American website with products from an American warehouse. 

    Note that by default, the system creates new stock when new websites are created.  However, the system does not assign that new stock to any of your websites; where you assign that stock is your decision. Also, when you assign new stock to a sales channel, any pre-existing stock with that name in that sales channel becomes unassigned.  

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-sales-channels.png)

4. Use the Sources area to match your sources to this stock.  To do so, click Assign Sources.

    On the Assign Sources page that opens, click the check box for the sources you want to apply to the new stock. Then click Done.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources2.png)
:--:
*Assign Sources Page* 

In the Assigned Sources grid, you can use the drag and drop functionality to influence source priority, which the Source Selection by Priority Algorithm uses.

So, if you have four sources Default, assigned to Stock1, then the algorithm tries to fulfill the order using Default first, then Test1, Test2, and Test3.

(This does not influence the Source grid on the Edit Product page.)


![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop.png)
:--:
*Changing Source Selection Algorithm Priority on the New Stock Page*

To move a source up or down, click the drag handle on the left and drag the source's rectangle.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop2.png)
:--:
*Changed Priority of Sources on New Stock Page*

