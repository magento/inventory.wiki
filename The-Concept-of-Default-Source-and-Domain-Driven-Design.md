Installing Magento 2 with Multi-Source Inventory on board should introduce neither performance nor usability difficulties for Magento Merchants and Administrators.

That's why we still should support existing admin UI for product configuration where there is the only field *Quantity*, which does not expose a knowledge about physical Sources used under the hood. 
[[MSI/admin-ui/qty.png]]
Because we no need to overwhelm Admin UI with different Source options for those merchants who have the only Source and not going to use Multi-Source possibilities.

But introducing the **Default** Role for Sources, which leads to adding _isDefault_ attribute to [SourceInterface](https://github.com/magento-engcom/msi/blob/0869236198cc9a67722922df71704180943b3db8/app/code/Magento/InventoryApi/Api/Data/SourceInterface.php) will violate Domain Driven Design (DDD) principles because there is no such Business Rull in Inventory Domain. 