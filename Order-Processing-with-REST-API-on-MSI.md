# Order Processing with REST API on MSI
This is the simplest example of Order Processing that takes into account all the new features that are specific for Multi Source Inventory. This step-by-step guide is written in the form of a tutorial.
## Getting started
### Complete these prerequisites
* Install a Magento 2.3.0 MSI (or later) instance.
* Install a REST client. You can use any REST client to send calls to Magento. [Postman](https://www.getpostman.com/) is recommended.
* Know how to construct a REST call in Magento. See [Construct a request](https://devdocs.magento.com/guides/v2.3/get-started/gs-web-api-request.html) for details.
* [Generate a local API reference](https://devdocs.magento.com/guides/v2.3/rest/generate-local.html).
* Find the [Magento MSI WebAPI wiki on Github](https://github.com/magento-engcom/msi/wiki/Source-WebAPI).
## Tutorial
### Step 1. Configure the store
The Default store needs additional configuration to run the REST calls mentioned in this tutorial.
#### Set the payment method
|Payment type|Configuration name|Enabled by default?|
|---|---|---|
|Check/Money Order|checkmo|Yes|
|Bank Transfer Payment|banktransfer|No|
|Cash on Delivery|cashondelivery|No|
|Purchase Order|purchaseorder|No|
|Zero Subtotal Checkout|free|No|

Magento default configuration is not configured to handle credit card payments out from the box. If you want to change which offline payments (or any other online payment method) are configured as a payment method, log in to Admin and select **Stores > Configuration > Sales > Payment Methods**. Then enable the payment method and click **Save**.
#### Configure supported shipping methods (optional)
|Shipping type|Configuration name|Enabled by default?|
|---|---|---|
|Flat rate|flatrate|Yes|
|Table rate|tablerate|Yes|
|Free shipping|freeshipping|No|

If you want to change which offline shipping methods are available, select **Stores > Configuration > Sales > Shipping Methods** in Admin. Enable or disable the shipping methods as desired, then click **Save**.
