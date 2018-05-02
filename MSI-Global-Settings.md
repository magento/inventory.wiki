A variety of settings are helpful in implementing MSI in Magento.  These include settings for the Source Selection Algorithm (SSA) and the settings in the Inventory Options List.

# Source Selection Algorithm
When configuring stock, you can specify which sources supply stock to specific web sites. For example, as an administrator for a site targeting Algerian customers making purchases through Algerian web sites, you can send products from Algerian warehouses. You can also specify alternative sources to supply stock to those sites, and prioritize the sources. 

The source selection algorithm in MSI considers the priority you set on each source when shipments are created. For example, if you have a site targeted to Belgian customers, you could configure the sources to first use a Belgian source by default, but if that source runs out of stock, the algorithm could then use a Dutch or French source.

It is also possible to have alternative algorithms to prioritize sources, if you extend the MSI feature with custom development. You could have one priority algorithm based upon geography, and another based upon expense of stock or a customer attribute. When the cost of stock changes, you could easily change algorithms to ensure the lowest cost.

## How the Source Selection Algorithm Works

The Source Selection Algorithm (SSA) receives the total number of requested stock-keeping units (SKUs) and their quantities, as well as the shipping addresses and priorities you provide (highest priority first or minimal delivery cost, and so on). The algorithm then provides a list of source items with quantities to deduct per each source item.

Based on results provided by the SSA, Magento proposes a deduction for each source item with its specified quantity. You can then modify the provided results, adjusting quantities for deduction, or even re-assigning sources from which deliveries happen. 

## Setting Priority of the Source Selection Algorithm

You can set the priority of the sources within a stock in the Sources area of the New or Edit Stock page and on the Source Selection Algorithm page in Shipping. 

### Sources Area of the New Stock Page

The Sources area of the New Stock page has a list of sources in the Assign Sources grid.  You can change the priority of the sources by dragging and dropping them to be in the order you would like.  The source at the top of the list has the highest priority, and the source at the bottom has the lowest priority.

Note that the Assign Sources grid on the Product Edit Page also has a similar list of sources in priority, but you cannot adjust priority from the Product Edit page.

You can get to the Assign Sources grid on the New Stock page by tapping Stores on the Admin menu, then choosing Manage Stocks, then Add New Stock, and scrolling down the page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-drag-n-drop.png)
:--:
*Changing Source Selection Algorithm Priority on the New Stock Page*

To move a source up or down, click the drag handle on the left and drag the source's rectangle up or down.

### Source Selection Algorithm Page in Shipping

The Source Selection Algorithm page in the Shipping path has more configurability.  To get to it, follow these steps:

1. Create stock and assign at least a couple of sources to it.
1. Create a product and assign it to the same sources.
1. Place an order for this product, and fulfill it with non-default stock.  To place the order:
    1. Tap Sales in the Admin menu.
    1. Choose Orders.
    1. Tap the Create new Order button.
    1. Choose existing customer or create a new one.
    1. Tap the Add Products button.
    1. Choose the product from the list.
    1. Tap the Submit Order button.
    1. Fill in required fields.
    1. Click Ship on the upper menu bar.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-get-to-ssa.png)
:--:
*Getting to the Source Selection Shipment Page*

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-ssa-ship.png)
:--:
*Source Selection Shipment Page*

The Source Selection Shipment page enables you to choose a specific source for a product shipment.  You make the choice in the Select Source menu. 

You can also choose the quantity of stock to deduct from the source you choose in the Qty To Deduct column.  

After choosing the source and assigning a quantity of stock, you can tap the Source Selection Algorithm to have the algorithm deduct the product from the stock.  

Tap Create Shipment to initiate the shipping process.

# Inventory Options List
This shows the inventory options that can be set, and at what level (global vs. product).  Most of these are on the Advanced Inventory page, but some are on the Assign Sources grid.

To open the Advanced Inventory page, tap Catalog on the Admin menu, then choose Products.  On the Products page, click Edit on the Action column for the product you are interested in, and scroll the Edit Products page down to the Sources area.  There tap the Advanced Inventory button, and the Advanced Inventory page opens.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-advanced-inventory.png)

Following are the inventory options and their descriptions.
 
| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------| 
| Manage Stock   | Y               | Y               | Global          | Stock    | Displays more options if set to Yes.
| Quantity (Assign Sources grid) | Y               | N               | Global   | Stock | Quantity of the item.  |
| Out-of-Stock Threshold | Y       | Y               | Global          | Stock    | Quantity to trigger notification.
| Minimum Qty Allowed in Shopping Cart | Y       | Y | Global          | Stock    | Determines the minimum number of the product that can be purchased in a single order.
| Maximum Qty Allowed in Shopping Cart | Y | Y       | Global          | Stock    | Determines the maximum number of the product that can be purchased in a single order.
| Qty Uses Decimals | Y            | N               | Global          | Source and Stock | If the quantity can be a decimal value, set Qty Uses Decimals to “Yes.”
| Allow Multiple Boxes for Shipping | Y | N | Global |                            | If not possible to fulfill from a single source, then more than one should be used. Otherwise it's possible to place items in the cart that cannot be purchased in combination.|
| Backorders    | Y  | Y | Global  | Source   | Can be No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer.
| Notify for Quantity Below | Y    | Y               | Global          | Source   | Enter the stock level that triggers a Quantity Below notification.
| Enable Qty Increments | Y        | Y               | Global          | Stock    | To sell the product in quantity increments, do the following: a. Set Enable Qty Increments to “Yes.” b. In the Qty Increments field, enter the number of products that must be purchased in an incremental step.
| Stock Status | Y  | N  | Global | Stock         | If the product is currently in stock, set Stock Status to “In Stock.”
| Automatically Return Credit Memo Item to Stock | N | Y | Global      | Source | The system handles stock returns automatically.

See Catalog > Managing Inventory for information about standard Magento use of the Advanced Inventory page. 