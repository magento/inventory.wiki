## List of new Inventory APIs

### Inventory Management 

All the services which reside under [Magento/InventoryApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventoryApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [SourceRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceRepositoryInterface.php) | Service to Retrieve, Save or Find (getList method) Source entity(-ies) | - |
| [StockRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockRepositoryInterface.php) | Service to Retrieve, Save, Find (getList method) or delete Stock entity(-ies) | - |
| [StockSourceLinksSaveInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockSourceLinksSaveInterface.php)| Save Sources to Stocks assignments |  - |
| [StockSourceLinksDeleteInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockSourceLinksDeleteInterface.php) | Remove Sources to Stocks assignments | - |
| [GetStockSourceLinksInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/GetStockSourceLinksInterface.php) | Service to retrieve Source to Stock links according to provided SearchCriteria | - |
| [GetSourcesAssignedToStockOrderedByPriorityInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/GetSourcesAssignedToStockOrderedByPriorityInterface.php) | Service to Retrieve Sources assigned to provided Stock sorted by priority | - |
| [SourceItemRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceItemRepositoryInterface.php) | Service to Find SourceItems (products assigned to sources with Quantity per Source) by provided SearchCriteria | - |
| - | - | - |
| - | - | - |
| - | - | - |
| - | - | - |