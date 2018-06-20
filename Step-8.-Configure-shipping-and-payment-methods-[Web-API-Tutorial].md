### Set the payment method

|Payment type|Configuration name|Enabled by default?|
|---|---|---|
|Check/Money Order|checkmo|Yes|
|Bank Transfer Payment|banktransfer|No|
|Cash on Delivery|cashondelivery|No|
|Purchase Order|purchaseorder|No|
|Zero Subtotal Checkout|free|No|

Magento default configuration is not configured to handle credit card payments out from the box. If you want to change which offline payments (or any other online payment method) are configured as a payment method, log in to Admin and select **Stores > Configuration > Sales > Payment Methods**. Then enable the payment method and click **Save**.
### Configure supported shipping methods (optional)

|Shipping type|Configuration name|Enabled by default?|
|---|---|---|
|Flat rate|flatrate|Yes|
|Table rate|tablerate|Yes|
|Free shipping|freeshipping|No|

If you want to change which offline shipping methods are available, select **Stores > Configuration > Sales > Shipping Methods** in Admin. Enable or disable the shipping methods as desired, then click **Save**.
Upon clicking **Save**, a notification message states that the cache needs to be refreshed. Click the **Cache Management** link to refresh the cache.

<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-7.-Make-the-additional-website-to-be-the-Sales-Channel-for-additional-stock-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-9.-Create-a-product-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>