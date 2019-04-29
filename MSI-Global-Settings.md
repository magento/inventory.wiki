![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) DEVELOP User Guide - This guide provides MSI Develop Branch/Active Development merchant information on Magento Multi Source Inventory (MSI) features and project.


***


MSI supports Magento inventory configuration settings at the product and global level, and provides additional settings that affect source availability and order shipment. As you modify these settings, you affect the calculated totals for salable quantities per source and sales channel.

* [Configuration Fall Back](#configuration-fall-back)
* [Inventory options](#inventory-options)
* [Assigned sources and quantities](#assigned-sources-and-quantities)
* [Configure global inventory defaults](#configure-global-inventory-defaults)
<!-- * [Configure Stock settings](#configure-stock-settings)
* [Configure Source settings](#configure-source-settings) -->
* [Configure per product settings](#configure-per-product-settings)

<!-- A number of settings can also be configured when creating and managing [Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources) and [Stocks](https://github.com/magento-engcom/msi/wiki/Create-Stock). -->

## Configuration Fall Back

Configurations override or apply in the following path of inheritance: <!-- Product > Source > Stock > Global Store --> Product **Sources **section overrides Product **Advanced Options** overrides global **Inventory **store configuration. <!-- With MSI, we introduced a Config Setting option for default setting inheritance found in the Advanced Options (from the Product page), Source, and Stock pages. These settings override configurations saved through Stores > Configurations and system values. -->

When Magento checks for custom settings to apply, it follows this order:

1. Magento checks for custom settings at the Product level in the **Sources** section. A few settings are available.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-product-sources-before.png)
    :--:
    *Sources section of Edit Product Page*
2. Magento then checks the Product **Advanced Inventory** settings.
3. If **Use Config Settings** is selected for settings, Magento checks for a value in the **Stores** > **Configuration** > **Inventory** page. <!-- Source and Stock level. -->
<!-- 3. If **Use Config Settings** is selected for Source and Stock, it checks for a value at the store system configuration. This setting is accessible through the Stores > Configuration > Inventory page.
4. If the **Use system value** is selected, the default system value is used (displayed as faded content). -->

<!-- ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/inventory-diagram-settings.png)
:--:
*Setting inheritance order* -->

For example, you may configure backorders differently across your store. You may have backorders configured as follows:

* Globally: Enable backorders for the store
<!-- * Stock: Enable backorders for all assigned sources -->
* Product: Disable backorders for a specific product

<!-- When Magento checks if backorders are capable for that product, it will deny orders when the quantity reaches zero, despite the Stock enabling backorders for that source.  -->

<!-- ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) **Technical Notes:** Magento configurations typically consist of _system values configuration_ stored in `system.xml` (cannot be edited by the Magento Admin after installation) and _system configuration_ store in the database (entered and saved through the Magento Admin). This default configuration cannot be changed through the Magento Admin after installation. -->

## Inventory options

The following table provides information on all product options and configurations for single and multi-source inventory management. For additional information, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/catalog/inventory.html).

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------|
| Manage Stock   | Y | Y  | Global | Stock  | Enables Magento to manage all inventory. Sets if inventory control is used for this product or all products in Magento. Displays more options if set to Yes. |
| Only X left Threshold | Y | Y  | Global  | Stock | Sets a quantity amount to notify when a specific amount is left available for purchase. This amount is tracked at the stock level. |
| Out-of-Stock Threshold | Y | Y | Global  | Stock | Your Safety Stock, Quantity to trigger an "out of stock" notification and to mitigate the risk of stockouts. This value affects backorders. Backorders **disabled**: We recommend entering a positive value over 0, such as 5 or 25. Backorders **enabled**: Enter a negative threshold for the maximum amount of allowed backorders, such as -5 or -25. A value of 0 acts as infinite stock. A positive value is ignored and treated as 0. See [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders) for details. |
| Minimum Qty Allowed in Shopping Cart | Y | Y | Global | Stock | Sets the minimum quantity of the product that can be purchased in a single order. |
| Maximum Qty Allowed in Shopping Cart | Y | Y | Global | Stock | Sets the maximum quantity of the product that can be purchased in a single order. |
| Qty Uses Decimals | Y | N | Global | Stock | Allows decimal amounts, instead of whole numbers, for the quantity of a product. This is helpful for products sold by weight, volume, or length. Specified on the level of Source, calculated on the Stock level based on assigned Sources |
| Allow Multiple Boxes for Shipping | Y | N | Global | Stock | Sets if parts of a product can be shipped separately. |
| Backorders  | Y  | Y | Global  | Source | Indicates if Backorders are allowed. The available options include: No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer. Specified on the level of Source, calculated on the Stock level based on assigned Sources. We recommend setting a value for the Out-of-Stock Threshold. See [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders) for details. |
| Notify for Quantity Below | Y | Y | Global | Source | Sets the quantity that triggers a Quantity Below notification, warning of low stock. This amount is deducted from the Salable Quantity. |
| Enable Qty Increments | Y  | Y | Global | Stock | Sets if the product can be sold in quantity increments. If enabled, enter the quantity of products that must be purchased in an incremental step. |
| Automatically Return Credit Memo Item to Stock | N | Y | Global | Stock | The system handles stock returns automatically. |

## Managing inventory in Magento

By default, the global setting **Manage Stock** enables when installing or upgrading to Magento 2.3 (with MSI). When enabled, you have access to all Inventory Management features for Single Source and Multi Source management. See the following section on configuring global defaults for details.

Depending on your implementation, you may want to enable or disable Magento management at different levels. For example, if you have an ERP system handling all inventory stock, simply disable this option.

We also support managing stock at different levels for complex management implementations:

* Product - Overrides all settings across the store for management
<!-- * Stock - Overrides global setting, enables/disables inventory management for assigned sources and websites -->
* Globally - Enables/disables inventory management globally for all products in the catalog unless overriden

## Configure global inventory defaults

You can configure global settings for all inventory through the **Stores** > **Configuration** > **Catalog** > **Inventory** page. The configurations set the default behavior and amounts as the system values for the entire website/store.

1. On the Admin sidebar, click **Stores**. Then under Settings, choose **Configuration**.

2. Select the **Store View** to edit:

    * To change all settings across all websites and stores, from the **Store View**, select **Default Config**.
    * To change a specific website, select the website from the list. You can only modify the **Only X left** per website or store view.

3. Click **Catalog**. Then choose **Catalog** and **Inventory**.

4. Under **Stock Options**, configure settings. We recommend considering the following:

    * Update the **Only X left** threshold. Clear the **Use system value** checkbox. Enter a positive amount to notify when only X amount are left in inventory. For example, enter 5 to send a notification when the quantity reaches 10 or below.
    * To display an “In Stock” or “Out of Stock” message on the product page, set **Display Products Availability In Stock on Storefront** to “Yes.”

5. Under **Product Stock Options**, configure settings. We recommend considering the following:

    * Modify the **Notify for Quantity Below**. Clear the **Use system value** checkbox. Enter a product amount for sending a notification of low stock for products. To override this amount per product, use the **Assigned Sources** grid per source or Advanced Inventory product options.
        * Positive amount: With Backorders disabled, enter a positive amount.
        * Zero amount: With Backorders enabled, entering zero allows for infinite backorders.
        * Negative amount: With Backorders enabled, we recommend entering a negative amount. The amount is added to the Salable Quantity. For example, enter -50 to allow orders up to this amount.
    * Enable or disable **Backorders**. Select an option from the drop-down menu:
        * No Backorders: Disables backorders for the entire store
        * Allow Qty Below 0: Allows for orders when the product quantity falls below zero
        * Allow Qty Below 0 and Notify Customer: Allows for backorders and notifies the customer the order is a backorder

             Modify the **Out of Stock Threshold** for disabled and enabled backorders. See [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders) for details.

    * Configure the **Out-of-Stock Threshold**. Clear the **Use system value** checkbox to enter a specific amount:
        * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
        * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory.
    * For Inventory Management, **Automatically Return Credit Memo Item to Stock** is set to "No." When submitting a credit memo, you enter and select to return stock to sources.

<!-- 6. Expand the **Legacy stock alignment** section. For products assigned to the Default Stock, set **Run asynchronously** to "Yes" to increase performance of product saves. We recommend enabling this option for best performance.

    To enable, you must configure an asynchronous queue manager in a command-line:

     ```bin/magento queue:consumer:start async.operations.all```

    For more information, see Magento DevDocs [Start message queue consumers](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-queue.html). -->

7. Expand the **Admin bulk operations** section, and configure settings.

    * **Runs asynchronously** is disabled by default. This option collects and runs bulk operations including Mass Actions (assign sources, unassign sources, transfer inventory) when they reach the **Asynchronous batch size**. We recommend reviewing your performance with bulk actions before enabling.

        To enable, you must configure an asynchronous queue manager in a command-line:

         ```bin/magento queue:consumer:start async.operations.all```

        For more information, see Magento DevDocs [Start message queue consumers](https://devdocs.magento.com/guides/v2.3/config-guide/cli/config-cli-subcommands-queue.html).

    * Set the **Asynchronous batch size** for the amount of processes to run in a batch when running bulk operations asynchronously. This value is 100 by default.

8. Click **Save Config**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-global-settings.png)
:--:
*Store Inventory Configuration*

For details on these settings, see the [Magento User Guide](https://docs.magento.com/m2/ce/user_guide/configuration/catalog/inventory.html).

<!-- ## Configure Stock settings

For existing or new [Stocks](https://github.com/magento-engcom/msi/wiki/Create-Stock), you can modify a subset of configuration settings.

1. On the Admin sidebar, click **Stores**. Then under Inventory, choose **Stocks**.

2. Edit an existing Stock, or create a new Stock.

3. Under **Configuration**, set optional configurations for the stock. These settings affect all assigned sources and corresponding products. The following are notable settings. For a description of configurations, see [Global and Product  Settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings).

    * To use Magento inventory management, ensure **Manage Stock** is set to Yes.

    * For the Out-of-Stock Threshold, clear the **Use system value** checkbox and enter a product amount.

        * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
        * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory.

    * For the **Notify for Quantity Below**, clear the **Use system value** checkbox and enter a product amount for sending a notification of low stock for products. This amount is subtracted from the Salable Quantity if Backorders is disabled.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-stock-configuration.png)
    :--:
    *Stock Configuration*

4. Save your work:

    *  To save your work and continue editing, click **Save & Continue**.
    *  To save your work and return to the Manage Sources page, click the down arrow and choose **Save & Close**.
    *  To save your work on the current source record and enter a new source, choose **Save & New**.


## Configure Source settings

For existing or new [Sources](https://github.com/magento-engcom/msi/wiki/Create-Sources), you can modify a subset of configuration settings.

1. On the Admin sidebar, click **Stores**. Then under Inventory, choose **Sources**.

2. Edit an existing Source, or create a new Source.

3. Under **Configurations**, complete optional configurations for the source. These settings affect all products assigned to the source.

    * Enable or disable Backorders for all products at the source level. To modify, clear the **Use Config Settings** checkbox and select an option from the drop-down menu:

        *  No Backorders - Disables backorders, restricting orders when the quantity reaches zero
        *  Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
        *  Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

    * Set a **Notify for Quantity Below** amount for all products at the source level. To modify, clear the **Use Config Settings** checkbox and enter an amount.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-source-configuration.png)
    :--:
    *Source Configuration*

4. Save your work:

    *  To save your work and continue editing, click **Save & Continue**.
    *  To save your work and return to the Manage Sources page, click the down arrow and choose **Save & Close**.
    *  To save your work on the current source record and enter a new source, choose **Save & New**.
-->

## Configure per product settings

You can override specific configuration settings per product. When modifying configuration settings per product, you can configure settings globally for the product through **Advanced Inventory**  and per source through the **Assign Sources** grid. The settings override all global settings, and must be maintained through this page. At any time, you can edit the settings back to the global by selecting the **Use config options** checkbox.

### Advanced Inventory settings

These settings affect the product across all sources, stocks, and globally in your store. If you have source level settings in the [Assigned Sources](#assigned-sources-grid) grid, those settings override these.

1. On the Admin sidebar, click **Catalog**. Then, choose **Products**.

2. Edit a product to configure specific product or global settings.

3. Scroll down to the **Sources** area. Then click **Advanced Inventory**. Any setting listed as *global* displays the current global setting for the store.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-adv-inventory.png)
    :--:
    *Advanced Inventory page*

4. Make changes as needed. As you make changes to these settings, they save strictly to this specific product affecting all thresholds and amounts across all sources and stocks for the product.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) To assign **Notify Quantity Use default** per source (Multi Source merchants), use the **Assigned Sources** grid of product pages.

5. Click **Save**.

For detailed information on backorders, see [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders).

### Assigned Sources grid

Configurations entered for the product per source overrides all other settings for the product through that source. For example, if you enable backorders for one of five sources on the product, only that source will support backorders. These settings fall back to the [Advanced Inventory](#advanced-inventory-settings) settings for the product, then to source, stock, and global.

1. On the Admin sidebar, click **Catalog**. Then, choose **Products**.

2. Edit a product to configure specific product or global settings.

3. Scroll down to the **Sources** area to modify settings in the grid.

4. For each source, configure one of the available settings.

| Name           | Product Option  | Config Option   | Scope           | Applied To | Description  |
| :------------- | :-------------: | :-------------: | :-------------: | ---------| ---------|
| Quantity | Y | N  | Global   | Source | Available on-hand inventory amount for the product per source. |
| Notify for Quantity Below | Y | Y  | Global | Source | Sets the quantity that triggers a Quantity Below notification, warning of low stock. This overrides the global threshold. This amount is deducted from the Salable Quantity. |
| Stock Status | Y  | N  | Global | Source | If the product is currently in stock, set Stock Status to “In Stock.”
<!-- | Backorders  | Y  | Y | Global  | Source | Indicates if Backorders are allowed. The available options include: No Backorders, Allow Qty Below 0, or Allow Qty Below 0 and Notify Customer. Specified on the level of Source, calculated on the Stock level based on assigned Sources. We recommend setting a value for the Out-of-Stock Threshold. See [Configure MSI backorders](https://github.com/magento-engcom/msi/wiki/Configure-MSI-backorders) for details. | -->

5. Click **Save**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-advanced-inv.png)
:--:
*Assigned Sources grid for a product*
