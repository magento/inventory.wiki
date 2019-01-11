![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) DEVELOP User Guide - This guide provides MSI Develop Branch/Active Development merchant information on Magento Multi Source Inventory (MSI) features and project. 

***

Backorders allow your store to continue selling products after the quantity reaches zero, or is effectively out of stock. When a customer order is a backorder, the funds are authorized and captured immediately, the processing status of the order does not change, and the shipping remains on-hold until stock is available.

Depending on your store and sales, you may want to enable backorders globally for all products or only on specific products.

* [Backorders settings and thresholds](#backorders-settings-and-thresholds)
* [Configure backorders globally](#configure-backorders-globally)
* [Configure backorders for a source](#configure-backorders-for-a-source)
* [Configure backorders per product](#configure-backorders-per-product)

## Backorder settings and thresholds

We recommend configuring specific thresholds and settings to best support backorders.

### Out-of-Stock Threshold

For **Out-of-Stock Threshold**, use a negative value for this threshold if you enable backorders to set the maximum amount of products that can be backordered before the product is truly considered out of stock. This amount adds to the salable quantity. The value set at the product level overrides any value set at the other levels.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) **Important:** If backorders is enabled at some level of configurations, we recommend a negative value for **Out-of-Stock Threshold**. If the value is positive due to [configuration fall back and dependencies](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings#configuration-fall-back), the value is ignored and treated as 0.

The following is an example:

* Quantity: 25
* Notify for Quantity Below: 10
* Only X left Threshold: 5
* Out of Stock Threshold: -50

The Salable Quantity for this product is 75 (25 - (-50)).

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-backorders-before.png)
:--:
*Example Salable Quantity before backorders enabled*

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-backorders-after.png)
:--:
*Example Salable Quantity after backorders enabled*

When customers purchase over 25 products, new orders enter as backorders. As the product's salable quantity reduces to 5 (70 items have been sold), the product page will display a message "Only 5 left" on front-end. When the salable quantity reaches 0, the product displays as Out of Stock in the storefront.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-storefront-xleft.png)
:--:
*Remaining X products*

### Notify for Quantity Below

The **Notify for Quantity Below** configuration option is configurable at the Global, Source, and Product level. It sends an email notification when a product's quantity reaches a low quantity. For this example, the notification sends when the product has a quantity of 10 or less. When backorders are enabled, the Notify for Quantity Below is not deducted from the Salable Quantity.

### Products in stock

Products must be set to **In Stock** status when enabling backorders. You can set this through the Product page. For Multi Source merchants, you must have at least one source marked as **In Stock**.

## Configure backorders globally

To enable backorders globally for all inventory in your store:

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Configuration**.

2. Select **Default Config** for the **Store View**.

3. Tap **Catalog**. Then choose **Catalog** and **Inventory**.

4. Under **Product Stock Options**, locate **Backorders**. Clear the **Use system value** checkbox and select an option from the drop-down menu:

    * No Backorders - Disables backorders, restricting orders when the quantity reaches zero
    * Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

5. Under **Product Stock Options**, locate **Out-of-Stock Threshold**. Clear the **Use system value** checkbox to enter an amount.

    * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
    * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory. A positive value is ignored and treated as 0.

6. Tap **Save Config**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-backorders-global.png)
:--:
*Backorders Global Setting Enabled*

## Configure backorders for a source

To configure backorders at the source level:

1. On the Admin sidebar, tap **Stores**. Then under Inventory, choose **Sources**.

2. Locate a source and click **Edit**.

3. Under **Configuration**, locate **Backorders**. Clear the **Use Config Settings** checkbox and select an option from the drop-down menu:

    * No Backorders - Disables backorders, restricting orders when the quantity reaches zero
    * Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

6. Tap **Save Config**.

7. **Recommended:** Set a negative amount for the **Out-of-Stock Threshold** when backorders are enabled. If you have backorders disabled globally, we recommend a custom setting at the product or stock level. For the amount consider the following:

    * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
    * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-source-configuration.png)
:--:
*Backorders Global Setting Enabled*


## Configure backorders per product

Product level configurations override all other configurations. You may want to configure backorders at the product level to override the settings at the global store or source level. For example, your store may globally support backorders. With product settings, you can disable backorders or change the Out-of-Stock threshold without affecting other products and sources.

To enable backorders per product:

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

2. Select a product to edit. Scroll down the page to the **Sources** area.

3. Tap **Advanced Inventory**. A page of product specific configurations displays. Any setting listed as *global* displays the current global setting for the store.

4. Locate **Backorders** and clear the **Use Config Setting** checkbox and select an option from the drop-down menu:

    * No Backorders - Disables backorders, restricting orders when the quantity reaches zero
    * Allow Qty Below 0 - Allows orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

5. Locate **Out-of-Stock Threshold** and clear the **Use Config Setting** checkbox to enter an amount.

    * Backorders _disabled_: Enter a positive amount over 0. For example, enter 2 to send a notification when the quantity reaches 2 or below, requiring additional stock to continue sales.
    * Backorders _enabled_: Enter a negative number below 0 or 0. For example, enter -50 to allow orders up to this amount. The amount is added to the Salable Quantity. A value of 0 allows infinite inventory.

6. Tap **Done**, then tap **Save**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-backorders-product.png)
:--:
*Backorders on Product Setting Enabled and Out-of-Stock set to -50*
