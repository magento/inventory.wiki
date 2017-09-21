Installing Magento 2 with Multi-Source Inventory on board should introduce neither performance nor usability difficulties for Magento Merchants and Administrators.

That's why we still should support existing admin UI for product configuration where there is the only field *Quantity*, which does not expose a knowledge about physical Sources used under the hood. 
[[MSI/admin-ui/qty.png]]
The main goal is to prevent from overwhelming Admin UI with different Source options for those merchants who have the only Source and not going to use Multi-Source possibilities.

But introducing the **Default** as a **Role** for Sources, which leads to adding _isDefault_ attribute to [SourceInterface](https://github.com/magento-engcom/msi/blob/0869236198cc9a67722922df71704180943b3db8/app/code/Magento/InventoryApi/Api/Data/SourceInterface.php), will violate Domain Driven Design (DDD) principles because there is no such Business Concept in Inventory Domain as _Default Source_. 

The _Default Source_ is a part of Catalog [Bounded Context](https://martinfowler.com/bliki/BoundedContext.html), but not Inventory One. It is Magento Catalog _wants_ to add a "special case" for installations with single source/stock to simplify Admin UI for those merchants. Thus, Inventory bounded context (read Inventory module and APIs declared as a part of its Service Contracts) should be **agnostic** to the Default Role Concept.

Thus, what we end up with.

As Inventory can't add awareness about Default Role of the Source. This business invariant should be added to the Catalog bounded context (but not to the Catalog module as it's demanded to prevent a formation of God-modules). Thus, it's recommended to introduce a dedicated module - **InventoryCatalog** where this logic would be placed. Doing so - both Domain Logic and Modularity would be respected.

There are two possible ways of adding this Business Rule in Magento 2:

1. Adding Extension Attribute (isDefault) for `SourceInterface` from InventoryCatalog module.
2. Introduce dedicated Services `getDefaultSource()` and `setDefaultSource(int $sourceId)`

It's proposed to go with option 2 to make APIs more operation/command oriented.


## Story Tasks on GitHub

GitHub Story Label for current Story is ["Default Source Concept"](https://github.com/magento-engcom/msi/labels/Default%20Source%20Concept)
Thus, you can find all the tickets related to the story following Story Label