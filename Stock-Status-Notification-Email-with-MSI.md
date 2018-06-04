## Notify Quantity and Product Alerts
Notify Quantity and Product Alerts are two separate features.  Notify Quantity is an MSI feature that monitors sources, while Product Alerts is a general Magento feature that monitors specific products and then emails customers watching for replenishment or price drops of those products.

## Notify Quantity

You can see the Notify Quantity field on the Product page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Assign Sources Section Showing Notify Quantity Field*

The Notify Quantity feature alerts admins when a stock is below the threshold set in the Assigned Sources grid (the default of which is set in Configuration > Inventory). 

In MSI, there is a Notify Quantity field for each product assigned to a source.  Having fewer products in stock available for a particular source than specified causes an alert to be sent to the admin merchant.


## Product Alerts
The Product Alerts feature emails customers when a product is back in stock or when there is a price drop.  Customers must have subscribed to a product alert. 

The Product Alerts configuration page is at Stores > Settings > Configuration > Catalog > Catalog.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-notification-email.png)
:--:
*Configurations of Stock Status Email with MSI*

The Magento User Guide has information about configuring Product Alert email notifications in Reference > Configuration Reference > Catalog > Catalog > Product Alerts.  


