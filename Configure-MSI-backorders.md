**New!** This content is new and in-progress for MSI.

***

Backorders allow your store to continue selling products after the quantity reaches zero, or is effectively out of stock. When a customer order is a backorder, the funds are authorized and captured immediately, the processing status of the order does not change, and the shipping remains on-hold until stock is available. Depending on your store and sales, you may want to enable backorders globally for all products or only on specific products. 

Currently, when backorders is enabled globally or for a product, the **Out-of-Stock Threshold** amount is ignored. The inventory quantity is considered unlimited or infinite. A negative threshold will be supported at a later time.

Products must be set to **In Stock** status when enabling backorders. You can set this through the Product page. For Multi Source merchants, you must have at least one source marked as **In Stock**.

* [Configure backorders globally](#configure-backorders-globally)
* [Configure backorders per product](#configure-backorders-per-product)

**Note:** Additional features for backorders will be available in a later release. 

## Configure backorders globally

To support backorders for all inventory in your store:

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Configuration**.

2. Select **Default Config** for the **Store View**.

3. Tap **Catalog**. Then choose **Catalog** and **Inventory**.

<!-- milestone 2 -  5. Under **Product Stock Options**, locate  **Out-of-Stock Threshold**. Click off the **Use Default** checkbox. You can enter a negative threshold to notify when backorders reducing the salable quantity to a specific negative threshold. For example, if you set this to -50, a notification sends when the quantity reaches this amount. -->

4. Under **Product Stock Options**, locate **Backorders**.  

5. Click off the **Use Default** checkbox and select an option from the drop-down menu:

    * No Backorders - Disables backorders for the entire store
    * Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

    **Note:** Backorders allow for an infinite quantity below 0, ignoring any configuration entered for **Out-of-Stock Threshold**. A negative threshold will be supported at a later time. <!-- milestone 2 - backorders allowed see https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1436 -->

8. Tap **Save Config**.

## Configure backorders per product

To enable backorders strictly per product:

1. On the Admin sidebar, tap **Catalog**. Then, choose **Products**.

2. Select a product to edit. Scroll down the page to the **Sources** area.

3. Tap **Advanced Inventory**. A page of product specific configurations displays. Any setting listed as *global* displays the current global setting for the store. 

4. Click off the **Use Default** checkbox and select an option from the drop-down menu:

    * No Backorders - Disables backorders for the entire store
    * Allow Qty Below 0 - Allows for orders when the product quantity falls below zero
    * Allow Qty Below 0 and Notify Customer - Allows for backorders and notifies the customer the order is a backorder

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-backorders-setting.png)
    :--:
    *Backorders Setting Enabled*

    **Note:** Backorders allow for an infinite quantity below 0, ignoring any configuration entered for **Out-of-Stock Threshold**. A negative threshold will be supported at a later time. <!-- milestone 2 - backorders allowed see https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1436 -->
<!-- milestone 2 -  5. Under **Product Stock Options**, locate  **Out-of-Stock Threshold**. Click off the **Use Default** checkbox. Enter a negative threshold to notify when backorders reducing the salable quantity to a specific negative threshold. For example, if you set this to -50, a notification sends when the quantity reaches this amount. -->

5. When done, tap **Done** then tap **Save** for the product.