The Notify Quantity feature alerts admins when a stock is below the threshold set in the Assigned Sources grid (and the default of which is set in Configuration > Inventory). 

“Product Alerts” notifies frontend customers through email that stock is low.

There are two types of Product Alerts
price drop
and product get back to stock
out of stock -> in stock



There is a difference between the 
* Notify Quantity feature (which alerts customers on the frontend that the available quantity is low) The Notify Quantity feature should not affect emails.
* Product Alerts feature, which emails customers when a product is back in stock.  Customers must have have subscribed to a product alert.

The MSI functionality affects email notifications by tracking the stock availability in the various sources.

In MSI, there is a Notify Quantity field for each product assigned to a source.  Having fewer products in stock available for a particular source than specified causes a notification to be sent to the admin merchant.

You can see the Notify Quantity field on the Product page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-advanced-inv.png)
:--:
*Assign Sources Section Showing Notify Quantity Field*

The Product Alerts configuration page is at Stores > Settings > Configuration > Catalog > Catalog.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-notification-email.png)
:--:
*Configurations of Stock Status Email with MSI*

The Magento User Guide has information about configuring email notifications in Reference > Configuration Reference > Catalog > Catalog > Product Alerts.  


