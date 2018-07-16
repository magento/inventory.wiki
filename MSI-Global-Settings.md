MSI supports Magento inventory configuration settings at the product and global level, and provides additional settings that affect source availability and order shipment. As you modify these settings, you affect the calculated totals for salable quantities per source and sales channel.  

* [Inventory Options](#inventory-options)
* [Assigned sources and quantities](#assigned-sources-and-quantities)
* [Configure global inventory defaults](#configure-global-inventory-defaults)
* [Configure per product settings](#configure-per-product-settings)

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) Some of these settings may only be available in a Multi Source environment, such as inventory and notifications per source.

## Inventory Options

You can modify global and product specific inventory options through the following locations in the Magento Admin:

* Inventory page in the **Stores** > **Configuration** settings 
* **Sources** section > [**Assigned Sources**](https://github.com/magento-engcom/msi/wiki/Assign-Inventory-and-Product-Notifications#assigning-products-to-sources-in-the-admin) grid when editing a product in **Catalog** > **Products**
* **Advanced Inventory** page when editing a product

All configuration options are applied on the stock level. The **Notify Quantity Below** on the **Assigned Sources** grid overrides the same configuration setting in **Advanced Inventory** or **Store** > **Configuration**. 

The following table provides information on all product options and configurations, including MSI information. For additional information, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/inventory.html). 

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------| 
| Manage Stock   | Y | Y  | Global | Stock  | Sets if inventory control is used for this product or all products in Magento. Displays more options if set to Yes. |
| Only X left Threshold | Y | Y  | Global  | Stock | Sets a quantity amount to notify when a specific amount is left available for purchase. This amount is tracked at the stock level. |
| Out-of-Stock Threshold | Y | Y | Global  | Stock | Quantity to trigger an "out of stock" notification. |
| Minimum Qty Allowed in Shopping Cart | Y | Y | Global | Stock | Sets the minimum quantity of the product that can be purchased in a single order.
| Maximum Qty Allowed in Shopping Cart | Y | Y | Global | Stock | Sets the maximum quantity of the product that can be purchased in a single order. |
| Qty Uses Decimals | Y | N | Global | Source | Allows decimal amounts, instead of whole numbers, for the quantity of a product. This is helpful for products sold by weight, volume, or length. Specified on the level of Source, calculated on the Stock level based on assigned Sources |
| Allow Multiple Boxes for Shipping | Y | N | Global | Stock | Sets if parts of a product can be shipped separately. |
| Backorders    | Y  | Y | Global  | Source | Indicates if Backorders are allowed. The available options include: No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer. Specified on the level of Source, calculated on the Stock level based on assigned Sources |
| Notify for Quantity Below | Y | Y | Global | Source | Sets the quantity that triggers a Quantity Below notification, warning of low stock. This setting is overriden by settings in the Assigned Sources grid. |
| Enable Qty Increments | Y  | Y | Global | Stock | Sets if the product can be sold in quantity increments. If enabled, enter the quantity of products that must be purchased in an incremental step. |
| Automatically Return Credit Memo Item to Stock | N | Y | Global | Stock | The system handles stock returns automatically. |

## Assigned sources and quantities

The following table provides information on product options in the **Assigned Sources** grid of product pages. You can enter inventory quantities and configure **Notify Quantity Use default** per source for Multi Source merchants.

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------| 
| Quantity | Y | N  | Global   | Source | Available amount for the product. Access the amount through the Assign Sources grid. |
| Notify for Quantity Below | Y | Y  | Global | Source | Sets the quantity that triggers a Quantity Below notification, warning of low stock. |
| Stock Status | Y  | N  | Global | Source | If the product is currently in stock, set Stock Status to “In Stock.” 

## Configure global inventory defaults

You can configure global settings for all inventory through the **Stores** > **Configuration** > **Inventory Defaults** page. The configurations set the default behavior and amounts used by all products per selected store view or as the default configuration for all stores.

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Configuration**.

2. Select the **Store View** to edit:

    * To change all settings across all websites and stores, from the **Store View**, select **Default Config**.
    * To change a specific website, select the website from the list.

        **Note:** You can only modify the **Only X left** per website or store view.

3. Tap **Catalog**. Then choose **Catalog** and **Inventory**.

4. Under **Stock Options**, locate the **Only X left** threshold. Click off the **Use Default** checkbox. Enter a positive amount to notify when only X amount are left in inventory. For example, enter 5 to send a notification when the quantity reaches 10 or below.

5. Under **Product Stock Options**, locate **Out-of-Stock Threshold**. Click off the **Use Default** checkbox. Enter a positive amount for notifying when out of stock. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales. This amount is ignored if backorders are enabled. <!-- milestone 2 - negative amount supported -->

6. Under **Product Stock Options**, locate **Notify for Quantity Below**. Click off the **Use Default** checkbox. Enter a product amount for sending a notification of low stock for products.

    **Note:** This can be overridden through each product in the Assigned Sources section.

7. Under **Product Stock Options**, locate **Backorders**. Click off the **Use Default** checkbox. Select an option from the drop-down menu:

    * No Backorders - Disables backorders for the entire store
    * Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

    **Note:** Backorders allow for an infinite quantity below 0, ignoring any configuration entered for **Out-of-Stock Threshold**. A negative threshold will be supported at a later time. <!-- milestone 2 - backorders allowed see https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1436 -->

8. Tap **Save Config**.

For details on these settings, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/configuration/catalog/inventory.html).

## Configure per product settings

You can override specific configuration settings per product. When modifying configuration settings per product, you access update the **Advanced Inventory** page when editing a product. The settings override all global settings, and must be maintained through this page. At any time, you can edit the settings back to the global by selecting the **Use config options** checkbox.

To modify settings per product:

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**. 

2. Edit a product to configure specific product or global settings.

3. Scroll down to the **Sources** area. Then tap **Advanced Inventory**. Any setting listed as *global* displays the current global setting for the store. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-adv-inventory.png)
:--:
*Advanced Inventory page*

4. Make changes as needed. As you make changes to these settings, they save strictly to this specific product affecting all thresholds and amounts across all sources and stocks for the product.

    **Note:** To assign **Notify Quantity Use default** per source (Multi Source merchants), use the **Assigned Sources** grid of product pages.

5. Tap **Save** when done.

For detailed information on backorders, see [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders).