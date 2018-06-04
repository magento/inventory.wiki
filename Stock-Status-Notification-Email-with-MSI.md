## Notify Quantity and Product Alerts
Notify Quantity and Product Alerts are two separate features.

## Notify Quantity
The Notify Quantity feature alerts admins when a stock is below the threshold set in the Assigned Sources grid (and the default of which is set in Configuration > Inventory). 

In MSI, there is a Notify Quantity field for each product assigned to a source.  Having fewer products in stock available for a particular source than specified causes an alert to be sent to the admin merchant.

You can see the Notify Quantity field on the Product page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Assign Sources Section Showing Notify Quantity Field*

## Product Alerts
The Product Alerts feature emails customers when a product is back in stock.  Customers must have have subscribed to a product alert. Product Alerts notify frontend customers through email that stock is low. There are two types of Product Alerts:

 * price drop
and 
 * product get back to stock (out of stock now in stock)

The Product Alerts configuration page is at Stores > Settings > Configuration > Catalog > Catalog.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-notification-email.png)
:--:
*Configurations of Stock Status Email with MSI*

The Magento User Guide has information about configuring Product Alert email notifications in Reference > Configuration Reference > Catalog > Catalog > Product Alerts.  


