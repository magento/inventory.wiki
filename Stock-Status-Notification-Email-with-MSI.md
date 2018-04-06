The Magento User Guide has information about configuring email notifications in Reference > Configuration Reference > Catalog > Catalog.  The MSI functionality affects email notifications by...

You can enable this feature for registered customers. There are several types of email alerts. 

Price change alert, second is in-stock alert. For each alert type you can choose the email template to use.

First Step is show Out of Stock Products\
Stores  >  Configuration  >  Catalog  >  Inventory  >  Display Out of Stock Products Option.

The Second Step is enable
Stores — Catalog — CatalogProduct Alerts — Allow Alert When Product Comes Back in Stock

Optional Step

Stores — Catalog — Catalog — Product Alerts Run Settings 
These settings will allow you to select how often Magento checks for changes that require alerts sent to the subscribers.

The in-stock alert setting creates a link called “Notify me when this product is in stock” for every product that is out of stock. Customers can click the link to subscribe to the alert. When the product is back in stock, customers receive an email notification that the product is available.

Email is only sent by the configured time (Magento cron job).

Products with alerts have a Product Alerts sections in the Product Information panel that lists the customers who have subscribed to an alarm.
https://medium.com/@LarsRoettig/enable-notify-me-when-this-product-is-in-stock-in-magento2-8a069932f57b