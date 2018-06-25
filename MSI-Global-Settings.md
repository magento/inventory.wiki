MSI supports configuration settings for Inventory available at the product and global store level, and provides additional settings that affect source availability and order shipment. 

All configurations affect the aggregated salable inventory of products available to sales channels for customer purchase. MSI tracks, calculates, and matches inventory to sales using the Source Selection Algorithm (SSA) and ensures a smooth checkout using Concurrent Checkout.

See the following information to understand SSA and to configure your inventory and MSI:

* [Source Selection Algorithm](#source-selection-algorithm)
* [Setting Source Priority](#setting-source-priority)
* [Inventory Options](#inventory-options)

## Source Selection Algorithm

With multiple source locations and carriers with various shipping options and fees, finding the best shipment option can be difficult. MSI uses the Source Selection Algorithm (SSA) to determine the best match for sources and shipping using order information (number of requested SKUs and destination address), aggregated stock quantities, source location, and configured settings for business needs. Merchants prioritize sources for fulfilling orders based on highest priority sources first, minimal delivery cost, and so on.

The algorithm weighs all information and provides a list of source items with quantities to deduct per each source item. Using these results, Magento reserves products for purchases, 

### What Affects SSA

When configuring stock, you specify sources and priority to supply stock for sales channels. A source can have priority in the scope of stock in one warehouse, but not necessarily in all warehouses as the source can be re-used in different stocks. The number of stocks and sources adds to the complexity for determining the best warehouse or store to fulfill an order. 

As the Salable Quantity depletes by reservations and shipment deductions, the algorithms works through the prioritized sources for the stock. Each received order per sales channel initiates the SSA to update inventory amounts per source, determine the best matching source, and reserve inventory. When you fulfill orders with multiple SKUs, the SSA may set multiple sources to fulfill. As a result, merchants may fulfill orders entirely from one source or in partial shipments between multiple sources.

As you add sources, inventory, and carriers, we recommend rerunning the SSA during order shipment to ensure the best possibly options are provided to ensure reduced costs, better inventory management across your sources, and so on.

### Accept or Override SSA Selections

Based on results provided by the SSA, Magento proposes a deduction for each source, inventory quantities per product, and carrier options. You can accept these deductions and shipment options, or modify the provided results. During shipment, you can adjust quantities for deduction, re-assign sources and carriers for shipment fulfillment, and even run SSA again to re-evaluate. 

SSA functions differently for Virtual and Downloadable products, which may not incur shipping costs. In these cases, the system runs the algorithm implicitly when it creates invoices, and always uses the suggested results. You cannot adjust these results for Virtual and Downloadable products.

### Custom Algorithms

MSI supports custom development and extensions to add alternative algorithms to prioritize sources. For example, you can have one priority algorithm based upon geography and another based upon expense of stock or a customer attribute. When the cost of stock changes, your implementation can easily change algorithms to ensure the lowest cost.

### Concurrent Checkout 

The Concurrent Checkout feature tracks and reserves sales, preventing sales from overselling stock, but only when each source is assigned to one stock. As products are added to cart and checkout completes, MSI enters a reservation against the aggregated product quantity. This protects the inventory through to shipment, ensuring customers correctly receive their ordered products. Reservations clear when the order is invoiced (deducting quantities) or an order is cancelled before invoice and shipment.

This feature, reservations, and the entire process is transparent to customers. They see information on stock quantities as normal through the product page and notifications through checkout. 

If you assign each source to only one stock, then you will never run into the situation where you could potentially oversell inventory when multiple users are checking out at the same time. In rare cases, you potentially have issues with overselling when you assign one or more sources to more than one stock. The situation may occur when customers compete for the last remaining stock of a product.

## Setting Source Priority 

You can set the priority of the sources through the Stock page and during shipment of an order. 

### Sources Area of the New Stock Page

The Sources area of the New Stock page has a list of sources in the Assign Sources grid.  You can change the priority of the sources by dragging and dropping them to be in the order you would like.  The source at the top of the list has the highest priority, and the source at the bottom has the lowest priority.

**Note:** The **Assign Sources** grid on the **Product Edit** page also has a similar list of sources in priority, but you cannot adjust priority from the Product Edit page.

You can get to the Assign Sources grid on the New Stock page by tapping Stores on the Admin menu, then choosing Manage Stocks, then Add New Stock, and scrolling down the page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-drag-n-drop.png)
:--:
*Changing Source Selection Algorithm Priority on the New Stock Page*

To move a source up or down, click the drag handle on the left and drag the source's rectangle up or down.

### SSA in Shipment

When shipping an order, you have additional options for rerunning or overriding the Source Selection Algorithm. For more information, see [Using MSI with Order Handling](https://github.com/magento-engcom/msi/wiki/Using-MSI-with-Order-Handling#apply-the-source-selection-algorithm-during-checkout).

## Inventory Options

You can modify global and product specific inventory options through the following locations in the Magento Admin:

* Inventory page in the **Stores** > **Configuration** settings 
* **Sources** section > [**Assigned Sources**](https://github.com/magento-engcom/msi/wiki/Using-MSI-with-Products#modifying-quantities-and-notifications-in-the-admin) grid when editing a product in **Catalog** > **Products**
* **Advanced Inventory** page when editing a product

All configuration options are applied on the stock level. The **Notify Quantity Below** on the **Assigned Sources** grid overrides the same configuration setting in **Advanced Inventory** or **Store** > **Configuration**. 

**Store Configurations and Advanced Inventory** - The following table provides information on all product options and configurations, including MSI information. For additional information, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/inventory.html). 

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------| 
| Manage Stock   | Y               | Y               | Global          | Stock    | Sets if inventory control is used for this product or all products in Magento. Displays more options if set to Yes. |
| Only X left Threshold | Y        | Y               | Global          | Source    | Sets a quantity amount to notify when a specific amount is left available for purchase. This amount is tracked at the site and source level. |
| Out-of-Stock Threshold | Y       | Y               | Global          | Stock    | Quantity to trigger an "out of stock" notification. |
| Minimum Qty Allowed in Shopping Cart | Y       | Y | Global          | Stock    | Sets the minimum quantity of the product that can be purchased in a single order.
| Maximum Qty Allowed in Shopping Cart | Y | Y       | Global          | Stock    | Sets the maximum quantity of the product that can be purchased in a single order. |
| Qty Uses Decimals | Y            | N               | Global          | Source and Stock | Allows decimal amounts, instead of whole numbers, for the quantity of a product. This is helpful for products sold by weight, volume, or length. |
| Allow Multiple Boxes for Shipping | Y | N | Global | Stock    | Sets if parts of a product can be shipped separately. |
| Backorders    | Y  | Y | Global  | Source   | Indicates if Backorders are allowed. The available options include: No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer. |
| Notify for Quantity Below | Y    | Y               | Global          | Source   | Sets the quantity that triggers a Quantity Below notification, warning of low stock. This setting is overriden by settings in the Assigned Sources grid. |
| Enable Qty Increments | Y        | Y               | Global          | Stock    | Sets if the product can be sold in quantity increments. If enabled, enter the quantity of products that must be purchased in an incremental step. |
| Automatically Return Credit Memo Item to Stock | N | Y | Global      | Source | The system handles stock returns automatically. |

**Assigned Sources** - The following table provides information on product options on the Assigned Sources. These override other settings, including global settings.

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------| 
| Quantity | Y               | N               | Global   | Stock | Available amount for the product. Access the amount through the Assign Sources grid. |
| Notify for Quantity Below | Y    | Y               | Global          | Source   | Sets the quantity that triggers a Quantity Below notification, warning of low stock. |
| Stock Status | Y  | N  | Global | Stock    | If the product is currently in stock, set Stock Status to “In Stock.” 

### Configure Advanced Inventory options

To open the **Advanced Inventory** page:

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**. 

2. Edit a product to configure specific product or global settings.

3. Scroll down to the **Sources** area. Then tap **Advanced Inventory**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-advanced-inventory.png)
:--:
*Advanced Inventory page*

4. Make changes as needed. 

### Configure Global Inventory Defaults

You can configure global settings for all inventory through the **Stores** > **Configuration** > **Inventory Defaults** page.

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Configuration**.

2. Select the **Store View** to edit:

    * To change all settings across all websites and stores, from the **Store View**, select Default Config.
    * To change a specific website, select the website from the list.

        **Note:** You can only modify the **Only X left** per website or store view.

3. Tap **Catalog**. Then choose **Catalog** and **Inventory**.

4. Under **Stock Options**, locate the **Only X left** threshold. Click off the **Use Default** checkbox. Enter a positive amount to notify when only X amount are left in inventory. For example, enter 5 to send a notification when the quantity reaches 10 or below.

5. Under **Product Stock Options**, locate **Out-of-Stock Threshold**. Click off the **Use Default** checkbox. Enter a positive amount for notifying when out of stock. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales. This amount is ignored if backorders are enabled. <!-- milestone 2 - negative amount supported -->

6. Under **Product Stock Options**, locate **Notify for Quantity Below**. Click off the **Use Default** checkbox. Enter a product amount for sending a notification of low stock for products.

    **Note:** This can be overridden through each product in the Assigned Sources section.

7. Under **Product Stock Options**, locate **Backorders**. Click off the **Use Default** checkbox. Select an option from the drop-down menu:

    * No Backorders
    * Allow Qty Below 0
    * Allow Qty Below 0 and Notify Customer

    **Note:** Backorders allow for an infinite quantity below 0, ignoring any configuration entered for **Out-of-Stock Threshold**. A negative threshold will be supported at a later time. <!-- milestone 2 - backorders allowed see https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1436 -->

8. Tap **Save Config**.

For details on these settings, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/configuration/catalog/inventory.html).