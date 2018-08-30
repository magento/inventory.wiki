## Deduction After Order Placement (Table 1)
|__Product Type__|__Magento__|__Magento with MSI__|
|---|---|---|
|Simple|+|+|
|Configurable|+|+|
|Grouped|+|+|
|Virtual|+|+|
|Bundle|+|+|
|Downloadable|+|+|

## Compensation for Order Cancelation (Table 2)
|__Product Type__|__Magento__|__Magento with MSI__|
|---|---|---|
|Simple|+|+|
|Configurable|+|+|
|Grouped|+|+|
|Virtual|+|+|
|Bundle|+|+|
|Downloadable|+|+|

## Compensation for Order Cancelation after Shipment (Table 3)
|__Product Type__|__Magento__|__Magento with MSI__|
|---|---|---|
|Simple|-|-|
|Configurable|+|-|
|Grouped|-|-|
|Virtual|N/A|N/A|
|Bundle|-|-|
|Downloadable|N/A|N/A|

Partial Shipment works this way: items that are already shipped([Table 3](https://github.com/magento-engcom/msi/wiki/Stock-Management-for-Order-Cancelation#compensation-for-order-cancelation-after-shipment-table-3)) and items that are still in inventory ([Table 2](https://github.com/magento-engcom/msi/wiki/Stock-Management-for-Order-Cancelation#compensation-for-order-cancelation-after-shipment-table-2)) 

## Compensation for Credit Memo Return to Stock is checked
|__Product Type__|__Magento__|__Magento with MSI__|
|---|---|---|
|Simple|+|+|
|Configurable|+|+|
|Grouped|+|-|
|Virtual|N/A|N/A|
|Bundle|+|+|
|Downloadable|N/A|N/A|
