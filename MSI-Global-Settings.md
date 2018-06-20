A variety of settings are helpful in implementing MSI in Magento.  These include settings for the Source Selection Algorithm (SSA) and the settings in the Inventory Options List.

# Source Selection Algorithm
When configuring stock, you can specify which sources supply stock to specific web sites. For example, as an administrator for a site targeting Algerian customers making purchases through Algerian web sites, you can send products from Algerian warehouses. You can also specify alternative sources to supply stock to those sites, and prioritize the sources.

The source selection algorithm in MSI considers the priority you set on each source when shipments are created. A source can have priority in the scope of stock in one warehouse, but not necessarily in all warehouses,  because the source can be re-used in different stocks.  For example, there could be a warehouse in Austin, Texas that has the highest priority in Texas stock, yet has low priority in USA stock. For another example, you could have a site targeted to Belgian customers, and could configure the sources to first use a Belgian source by default, but if that source runs out of stock, the algorithm could then use Dutch or French sources.

It is also possible to have alternative algorithms to prioritize sources, if you extend the MSI feature with custom development. You could have one priority algorithm based upon geography, and another based upon expense of stock or a customer attribute. When the cost of stock changes, you could easily change algorithms to ensure the lowest cost.

## How the Source Selection Algorithm Works

The Source Selection Algorithm (SSA) receives the total number of requested stock-keeping units (SKUs) and their quantities, as well as the shipping addresses and priorities you provide (highest priority first or minimal delivery cost, and so on). The algorithm then provides a list of source items with quantities to deduct per each source item.

Based on results provided by the SSA, Magento proposes a deduction for each source item with its specified quantity. You can then modify the provided results, adjusting quantities for deduction, or even re-assigning sources from which deliveries happen.

There is another procedure for Virtual and Downloadable products, which have no tangible shipping at all. In these cases, the system runs the Source Selection Algorithm (SSA) implicitly when it creates invoices, and always uses the suggested results (you could not adjust the results of the SSA for Virtual and Downloadable products, but there is no reason to).

## Setting Priority of the Source Selection Algorithm

You can set the priority of the sources within a stock in the Sources area of the New or Edit Stock page and on the Source Selection Algorithm page in Shipping.

### Sources Area of the New Stock Page

The Sources area of the New Stock page has a list of sources in the Assign Sources grid.  You can change the priority of the sources by dragging and dropping them to be in the order you would like.  The source at the top of the list has the highest priority, and the source at the bottom has the lowest priority.

Note that the Assign Sources grid on the Product Edit Page also has a similar list of sources in priority, but you cannot adjust priority from the Product Edit page.

You can get to the Assign Sources grid on the New Stock page by tapping Stores on the Admin menu, then choosing Manage Stocks, then Add New Stock, and scrolling down the page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-drag-n-drop.png)
:--:
*Changing Source Selection Algorithm Priority on the New Stock Page*

To move a source up or down, click the drag handle on the left and drag the source's rectangle up or down.

### Source Selection Algorithm Page in Shipping

The Source Selection Algorithm page in the Shipping path has more configurability. It is described in the [Using MSI with Order Handling](https://github.com/magento-engcom/msi/wiki/Using-MSI-with-Order-Handling) section under Apply the Source Selection Algorithm During Checkout for Admin Panel Orders.

# Inventory Options List
This shows the inventory options that can be set, and at what level (global vs. product).  Most of these are on the Advanced Inventory page, but some are on the Assign Sources grid.

To open the Advanced Inventory page, tap Catalog on the Admin menu, then choose Products.  On the Products page, click Edit on the Action column for the product you are interested in, and scroll the Edit Products page down to the Sources area.  There tap the Advanced Inventory button, and the Advanced Inventory page opens.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-advanced-inventory.png)

Following are the inventory options and their descriptions. Note that all the Configuration Options except the Notify Qty on the Product Edit page are applied on the stock level, while the Notify Qty on the Product Edit page is applied to sources.

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------|
| Manage Stock   | Y               | Y               | Global          | Stock    | Displays more options if set to Yes.
| Quantity (Assign Sources grid) | Y               | N               | Global   | Stock | Quantity of the item.  |
| Out-of-Stock Threshold | Y       | Y               | Global          | Stock    | Quantity to trigger notification.
| Minimum Qty Allowed in Shopping Cart | Y       | Y | Global          | Stock    | Determines the minimum number of the product that can be purchased in a single order.
| Maximum Qty Allowed in Shopping Cart | Y | Y       | Global          | Stock    | Determines the maximum number of the product that can be purchased in a single order.
| Qty Uses Decimals | Y            | N               | Global          | Source and Stock | If the quantity can be a decimal value, set Qty Uses Decimals to “Yes.”
| Allow Multiple Boxes for Shipping | Y | N | Global |                            | Determines if parts of the product can be shipped separately. Options: Yes / No.|
| Backorders    | Y  | Y | Global  | Source   | Can be No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer.
| Notify for Quantity Below | Y    | Y               | Global          | Source   | Enter the stock level that triggers a Quantity Below notification.
| Enable Qty Increments | Y        | Y               | Global          | Stock    | To sell the product in quantity increments, do the following: a. Set Enable Qty Increments to “Yes.” b. In the Qty Increments field, enter the number of products that must be purchased in an incremental step.
| Stock Status | Y  | N  | Global | Stock         | If the product is currently in stock, set Stock Status to “In Stock.”
| Automatically Return Credit Memo Item to Stock | N | Y | Global      | Source | The system handles stock returns automatically.

See Catalog > Managing Inventory for information about standard Magento use of the Advanced Inventory page.
