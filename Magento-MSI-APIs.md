## List of new Inventory APIs

### List of Inventory APIs and their legacy matches if any

All the services which reside under [Magento/InventoryApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventoryApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [SourceRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceRepositoryInterface.php) | Service to Retrieve, Save or Find (getList method) Source entity(-ies) | - |
| [StockRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockRepositoryInterface.php) | Service to Retrieve, Save, Find (getList method) or delete Stock entity(-ies) | - |
| [StockSourceLinksSaveInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockSourceLinksSaveInterface.php)| Save Sources to Stocks assignments |  - |
| [StockSourceLinksDeleteInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/StockSourceLinksDeleteInterface.php) | Remove Sources to Stocks assignments | - |
| [GetStockSourceLinksInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/GetStockSourceLinksInterface.php) | Service to retrieve Source to Stock links according to provided SearchCriteria | - |
| [GetSourcesAssignedTo StockOrderedByPriorityInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/GetSourcesAssignedToStockOrderedByPriorityInterface.php) | Service to Retrieve Sources assigned to provided Stock sorted by priority | - |
| [SourceItemRepositoryInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceItemRepositoryInterface.php) | Service to Find SourceItems (products assigned to sources with Quantity per Source) by provided SearchCriteria | [StockItemRepositoryInterface::getList](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockItemRepositoryInterface.php#L41) |
| [SourceItemsSaveInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceItemsSaveInterface.php) | Service to save SourceItems (quantites and stock statuses of products on Sources) | [StockItemRepositoryInterface::save](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockItemRepositoryInterface.php#L25) |
| [SourceItemsDeleteInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/SourceItemsDeleteInterface.php) | Service to delete SourceItems (quantites and stock statuses of products on Sources) | [StockItemRepositoryInterface::delete or deleteById](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockItemRepositoryInterface.php#L49) |
| [GetSourceItemsBySkuInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryApi/Api/GetSourceItemsBySkuInterface.php) | Service to retrieve all product to Sources assignments by provided SKU | - |

### Inventory Catalog API 

All the services which reside under [Magento/InventoryCatalogApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventoryCatalogApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [DefaultSourceProviderInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryCatalogApi/Api/DefaultSourceProviderInterface.php) | Service to retrieve Default Source code | - |
| [DefaultStockProviderInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryCatalogApi/Api/DefaultStockProviderInterface.php) | Service to retrieve Default Stock Id | - |
| [BulkInventoryTransferInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryCatalogApi/Api/BulkInventoryTransferInterface.php) | Service to fully transfer the whole quantity of products from Origin to Destination source | - |
| [BulkPartialInventoryTransferInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryCatalogApi/Api/BulkPartialInventoryTransferInterface.php) | Service to run bulk partial inventory transfer for specified items | - |

### Inventory Sales API 

All the services which reside under [Magento/InventorySalesApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventorySalesApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [StockResolverInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/StockResolverInterface.php) | Service to resolve linked Stock by provided sales channel type and code | [StockRegistryInterface::getStock](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockRegistryInterface.php#L23) |
| [GetStockBySalesChannelInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/GetStockBySalesChannelInterface.php) | Service to resolve linked Stock to provided sales channel object | [StockRegistryInterface::getStock](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockRegistryInterface.php#L23) |
| [IsProductSalableInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/IsProductSalableInterface.php) | Service to check whether product salable | [StockRegistryInterface::getProductStockStatus](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockRegistryInterface.php#L62) and [StockRegistryInterface::getProductStockStatusBySku](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockRegistryInterface.php#L70) and [StockRegistryInterface::getStockStatusBySku](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockRegistryInterface.php#L53) |
| [IsProductSalable ForRequestedQtyInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/IsProductSalableForRequestedQtyInterface.php) |  Service to check whether product salable for Requested Quantity (used for Shopping Cart and Checkout) | [StockStateInterface::checkQuoteItemQty](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockStateInterface.php#L41) and [StockStateInterface::checkQty](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockStateInterface.php#L52) |
| [GetProductSalableQtyInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/GetProductSalableQtyInterface.php) | Get Product Salable Quantity (aggregated stock quantity including reservations) | [StockStateInterface::getStockQty](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockStateInterface.php#L72) or just retrieve Qty from [StockStatus](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/Data/StockStatusInterface.php#L65) entity |
| [PlaceReservations ForSalesEventInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySalesApi/Api/PlaceReservationsForSalesEventInterface.php) | Place Reservation in the scope some sales event (i.e. Order Placement, Shipment creation, Credit Memo creation, Order Cancelation and so on) | [RegisterProductSaleInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/RegisterProductSaleInterface.php) and [RevertProductSaleInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/RevertProductSaleInterface.php) |

### Inventory Configuration API 

All the services which reside under [Magento/InventoryConfigurationApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventoryConfigurationApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [GetStockItemConfigurationInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryConfigurationApi/Api/GetStockItemConfigurationInterface.php) | Service to retrieve Stock Item configuration by SKU and Stock Id | Catalog Inventory configuration stored in [StockItem](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/Data/StockItemInterface.php) entity|
| [SaveStockItemConfigurationInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryConfigurationApi/Api/SaveStockItemConfigurationInterface.php) | Service to save Stock Item configuration | Stock Configuration saved via [StockItemRepositoryInterface::save](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/CatalogInventory/Api/StockItemRepositoryInterface.php#L25) |

### Inventory Source Selection Algorithm (SSA) API 

All the services which reside under [Magento/InventorySourceSelectionApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventorySourceSelectionApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [GetDefaultSourceSelectionAlgorithmCodeInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySourceSelectionApi/Api/GetDefaultSourceSelectionAlgorithmCodeInterface.php) | Service to Get Default Source Selection Algorithm (SSA) code | - |
| [GetSourceSelectionAlgorithmListInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySourceSelectionApi/Api/GetSourceSelectionAlgorithmListInterface.php) | Service to get the whole Source Selection Algorithm (SSA) list | - |
| [SourceSelectionServiceInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventorySourceSelectionApi/Api/SourceSelectionServiceInterface.php) | Service to run specified Source Selection Algorithm (SSA) based on provided Inventory Request object  | - |

### Inventory Export Aggregated Stock Data API 

All the services which reside under [Magento/InventoryExportStockApi/Api](https://github.com/magento-engcom/msi/tree/2.3-develop/app/code/Magento/InventoryExportStockApi/Api) namespace.

| Service | Description | Legacy analog |
|---------|-----------|-----|
| [ExportStockIndexDataInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryExportStockApi/Api/ExportStockIndexDataInterface.php) | Service to return Salable Quantities for provided Sales Channel NOT including placed reservations (for completed Orders). Less precise, but very quick like a rabbit | - |
| [ExportStockSalableQtyInterface](https://github.com/magento-engcom/msi/blob/2.3-develop/app/code/Magento/InventoryExportStockApi/Api/ExportStockSalableQtyInterface.php) | Service to return Salable Quantities for provided Sales Channel Including placed reservations (for completed Orders). Precise, but very performance efficient like a turtle | - |
