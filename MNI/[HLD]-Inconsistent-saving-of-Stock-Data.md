Table of Contents
=================
* [Problem](#problem)
* [Proposed solution](#proposed-solution)
* [Implementation steps](#implementation-steps)
  * 1.&nbsp;Update Product model
  * 2.&nbsp;Remove the 'quantity_and_stock_status'  attribute backend model
  * 3.&nbsp;Create a single point of stock data processing
    * 3.1. Unite logic in a single processing point
    * 3.2. Move validation logic from ProductRepositoryPlugin to a separate class. 
  * 4.&nbsp; Refactor the Product form
  * 5.&nbsp; Refactor the Configurable Product form
  * 6.&nbsp; Refactor functional tests
  * 7.&nbsp; Fix import and export
    * 7.1. Skip attribute from import
    * 7.2. [Important!] Check possibility to disable/enable the Out of Stock status when importing products
  * 8.&nbsp; Fix Product model
    * 8.1. Replace 'getExtensionAttributes' method
    * 8.2. Fix 'toArray' and 'fromArray'
    * 8.3. Remove reindexing from 'afteave'
  * 9.&nbsp; Resolve problem with origidata
  * 10.&nbsp; Required integration tests
    * 10.1. Create tests
    * 10.2. Remove test
    * 10.3. Update all integration tests fixtures (optional, but recommded)
  * 11.&nbsp; Fixes in EE
    * 11.1. Update map in ElasticSearch
    * 11.2 Support (magento2ee/app/code/Magento/Support/etc/report.xml)
    * 11.3 VisualMerchandiser (magento2ee/app/code/Magento/VisualMerchandiser/etc/config.xml)
    
## Problem
Incorrect and inconsistent behavior when creating or updating the stock data via model/repository.

Now we can update stock data in several ways:
```php
// 1. set via quantity_and_stock_status attribute (used in product form, used in configurable product form for saving variations, used in functional tests)
$product->setQuantityAndStockStatus($data);
// 2. set via stock_data (used in test fixtures, used in several places with custom logic)
$product->setStockData($data);
// 3. set via Stock Item (now it is proper way for stock data managing)
$stockItem = $product->getExtensionAttributes()->getStockItem();
$this->dataObjectHelper->populateWithArray(
    $stockItem,
    $expectedData,
    StockItemInterface::class
);
$this->productRepository->save($product);
```
Also, we have a "strange" logic of "how to manage some fields of a stock item". 
And there are different ways of saving data via model or repository.

## Proposed solution
1. Сreate a single point of data (source of truth) for write operations. A good point is **_StockItemRepositoryInterface_** and **_StockItemInterface_**
2. Remove all logic based on **_quantity_and_stock_status_** and **_stock_data_**
3. Code base refactoring (forms, fixtures)

## Implementation steps
### 1. Update Product model
```php
// \Magento\Catalog\Model\Product
class Product 
...
    public function __construct(
        ...
        array $data = [],
        StockRegistryInterface $stockRegistry = null,
        HydratorInterface $hydrator = null    
    ) {
        ...
        $this->stockRegistry = $stockRegistry ?: \Magento\Framework\App\ObjectManager::getInstance()
            ->get(StockRegistryInterface::class);
        $this->hydrator = $hydrator ?: \Magento\Framework\App\ObjectManager::getInstance()
            ->get(HydratorInterface::class);
    }
    ... 
    /**
     * {@inheritdoc}
     *
     * This method has been overridden only for backward compatible work with stock item (stock_data,
     * quantity_and_stock_status keys)
     *
     * Use \Magento\Catalog\Api\Data\ProductExtensionInterface::getStockItem for retrieving of stock item data (or stock
     * status index)
     * Use \Magento\Catalog\Api\Data\ProductInterface for retrieving of product data
     *
     * @deprecated
     */
    public function getData($key = '', $index = null)
    {
        if ('stock_data' === $key) {
            $result = $this->getStockData();
        } elseif ('quantity_and_stock_status' === $key) {
            $result = $this->getQuantityAndStockStatus();
        } else {
            $result = parent::getData($key, $index);
        }
        return $result;
    }
    
    /**
     * {@inheritdoc}
     *
     * This method has been overridden only for backward compatible work with stock item (stock_data,
     * quantity_and_stock_status keys)
     *
     * Use \Magento\Catalog\Api\Data\ProductExtensionInterface::setStockItem for updating of stock item data
     * Use \Magento\Catalog\Api\Data\ProductInterface for updating of product data
     *
     * @deprecated
     */
    public function setData($key, $value = null)
    {
        if ('stock_data' === $key) {
            $result = $this->setStockData($value);
        } elseif ('quantity_and_stock_status' === $key && is_array($value)) {
            $result = $this->setQuantityAndStockStatus($value);
        } else {
            $result = parent::setData($key, $value);
        }
        return $result;
    }
    
    /**
     * @return array
     * @deprecated Use \Magento\Catalog\Api\Data\ProductExtensionInterface::getStockItem for retrieving of stock item
     * data (or stock status index)
     */
    public function getStockData()
    {
        $stockItem = $this->resolveStockItem();
        return $this->hydrator->extract($stockItem);
    }
    
    /**
     * @param array $stockData
     * @return $this
     * @deprecated Use \Magento\Catalog\Api\Data\ProductExtensionInterface::setStockItem for updating of stock item data
     */
    public function setStockData(array $stockData)
    {
        $stockItem = $this->resolveStockItem();
        $this->dataObjectHelper->populateWithArray(
            $stockItem,
            $stockData,
            StockItemInterface::class
        );
        return $this;
    }
    
    /**
     * @return array
     * @deprecated Use \Magento\Catalog\Api\Data\ProductExtensionInterface::getStockItem for retrieving of stock item
     * data (or stock status index)
     */
    public function getQuantityAndStockStatus()
    {
        return $this->getStockData();
    }
    
    /**
     * @param array $quantityAndStockStatusData
     * @return $this
     * @deprecated Use \Magento\Catalog\Api\Data\ProductExtensionInterface::setStockItem for updating of stock item data
     */
    public function setQuantityAndStockStatus(array $quantityAndStockStatusData)
    {
        return $this->setStockData($quantityAndStockStatusData);
    }
    
    /**
     * @return StockItemInterface
     */
    private function resolveStockItem()
    {
        $extensionAttributes = $this->getExtensionAttributes();
        $stockItem = $extensionAttributes->getStockItem();
        if (null === $stockItem) {
            $stockItem = $this->stockRegistry->getStockItem($this->getId());
            $extensionAttributes->setStockItem($stockItem);
            $stockItem->setProduct($this);
        }
        return $stockItem;
    }
```
Also we can resolve the logic above in plugins in the _CatalogInventory_ module.

### 2. Remove the 'quantity_and_stock_status'  attribute backend model
Remove the _\Magento\Catalog\Model\Product\Attribute\Backend\Stock_ attribute backend model.

Taking into account proposed changes, it makes no sense to keep this logic.

### 3. Create a single point of stock data processing
#### **3.1. Unite logic in a single processing point**
The logic of the following classes:
* _\Magento\CatalogInventory\Model\Plugin\AroundProductRepositorySave_
* _\Magento\CatalogInventory\Observer\SaveInventoryDataObserver_
should be united in a single "processing" point. It could be a _SaveInventoryProcessor_ class, like in the example below.

**PAY ATTENTION**: this logic is need ONLY for BI (saving stock item data on product save). In propel way we need to save _StockItem_ only via _StockItemRepositoryInterface_
Also we now save via _stockregistry_ only for BI.

```php
/**
 *  Dockblock like as "this logic is need ONLY for BI (saving stock item data on product save). In propel way we need to save StockItem only via StockItemRepository"
 */
class SaveInventoryProcessor (NOT INTERFACE)
{
    /**
     * Saving product inventory data
     *
     * @param Product $product
     * @return $this
     * @throws LocalizedException
     */
    public function execute(Product $product)
    {
        $stockItem = $this->getStockItemToBeUpdated($product);
        if (null !== $stockItem) {
            $stockItem->setProductId($product->getId());
            $stockItem->setWebsiteId($this->stockConfiguration->getDefaultScopeId());
            $this->stockItemValidator->validate($product, $stockItem);
            $this->stockRegistry->updateStockItemBySku($product->getSku(), $stockItem);
        }
        return $this;
    }
    
    /**
     * Return the stock item that needs to be updated
     *
     * @param ProductInterface $product
     * @return StockItemInterface|null
     */
    private function getStockItemToBeUpdated($product)
    {
        $stockItem = null;
        $extendedAttributes = $product->getExtensionAttributes();
        if ($extendedAttributes !== null) {
            $stockItem = $extendedAttributes->getStockItem();
        }
    
        if ($stockItem === null) {
            $stockItem = $this->stockRegistry->getStockItem($product->getId());
        }
        return $stockItem;
    }
}
```
**The processing logic of saving data via model and via product repository must be the same!**

#### 3.2. Move validation logic from ProductRepositoryPlugin to a separate class. 
For example:
```php
<?php
/**
 * Copyright © 2016 Magento. All rights reserved.
 * See COPYING.txt for license details.
 */
namespace Magento\CatalogInventory\Model;

use Magento\Catalog\Api\Data\ProductInterface;
use Magento\CatalogInventory\Api\Data\StockItemInterface;
use Magento\CatalogInventory\Api\StockConfigurationInterface;
use Magento\CatalogInventory\Api\StockRegistryInterface;
use Magento\Framework\Exception\LocalizedException;

/**
 * StockItemValidator
 */
class StockItemValidator (NOT INTERFACE)
{
    /**
     * @var StockConfigurationInterface
     */
    private $stockConfiguration;

    /**
     * @var StockRegistryInterface
     */
    private $stockRegistry;

    /**
     * @param StockConfigurationInterface $stockConfiguration
     * @param StockRegistryInterface $stockRegistry
     */
    public function _construct(
        StockConfigurationInterface $stockConfiguration,
        StockRegistryInterface $stockRegistry
    ) {
        $this->stockConfiguration = $stockConfiguration;
        $this->stockRegistry = $stockRegistry;
    }

    /**
     * @param ProductInterface $product
     * @param StockItemInterface $stockItem
     * @throws LocalizedException
     * @return void
     */
    public function validate(ProductInterface $product, StockItemInterface $stockItem)
    {
        $defaultScopeId = $this->stockConfiguration->getDefaultScopeId();
        $defaultStockId = (int)$this->stockRegistry->getStock($defaultScopeId)->getStockId();
        $stockId = (int)$stockItem->getStockId();
        if ($stockId !== null && $stockId !== $defaultStockId) {
            throw new LocalizedException(
                __('Invalid stock id: %1. Only default stock with id %2 allowed', $stockId, $defaultStockId)
            );
        }

        $stockItemId = $stockItem->getItemId();
        if ($stockItemId !== null && (!is_numeric($stockItemId) || $stockItemId <= 0)) {
            throw new LocalizedException(
                __('Invalid stock item id: %1. Should be null or numeric value greater than 0', $stockItemId)
            );
        }

        $defaultStockItemId = $this->stockRegistry->getStockItem($product->getId())->getItemId();
        if ($defaultStockItemId && $stockItemId !== null && $defaultStockItemId !== $stockItemId) {
            throw new LocalizedException(
                __('Invalid stock item id: %1. Assigned stock item id is %2', $stockItemId, $defaultStockItemId)
            );
        }
    }
}
```
Also need to investigate about moving this logic in _StockItemReposioty_

### 4. Refactor the Product form
Currently, the product form sends data to the server in two keys:
1. _stock_data_
2. _quantity_and_stock_status_
After refactoring, the form should send data in a single field.

he best way is to keep the data consistent with Magento WebAPI:
```php
[
    ProductInterface::EXTENSION_ATTRIBUTES_KEY => [
        'stock_item' => [
            StockItemInterface::QTY => 1000,
            StockItemInterface::IS_IN_STOCK => true,
            ...
        ],
    ]
```

You will also need to update:
1. Form modification in _CatalogInventoryStaging_
2. Form modification in _ScalableInventory_
3. Staging integration tests (for example: _\Magento\CatalogStaging\Controller\Adminhtml\Product\BundleTest_)
3. _**\Magento\CatalogInventory\Ui\DataProvider\Product\Form\Modifier\AdvancedInventory::modifyData**_

### 5. Refactor the Configurable Product form
For this refactoring, you will need to:
* update the _Configurations_ section in configurable product form (creating and updating)
* remove logic from _\Magento\ConfigurableProduct\Model\Product\VariationHandler_

```php
if (!isset($postData['stock_data']['is_in_stock'])) {
    $stockStatus = $parentProduct->getQuantityAndStockStatus();
    $postData['stock_data']['is_in_stock'] = $stockStatus['is_in_stock'];
}
```

### 6. Refactor functional tests
The table below shows how many times the entities we're changing occur in functional tests.

Name | Occurrences in CE | Occurrences in EE
------------ | ------------- | -------------
stock_data | 56 | 3
quantity_and_stock_status | 264 | 28


### 7. Fix import and export
#### 7.1. Skip attribute from import
For _\Magento\CatalogImportExport\Model\Import\Product\Type\AbstractType_:
```php
namespace Magento\CatalogImportExport\Model\Import\Product\Type;
abstract class AbstractType
{
    /**
     * This property has been added in scope of work for backward compatible of stock item processing (work with
     * stock_data and quantity_and_stock_status keys)
     * quantity_and_stock_status attribute will be deleted
     *
     * @deprecated
     * @var array
     */
    private $attributesToSkip = ['quantity_and_stock_status'];
    ...
    public function prepareAttributesWithDefaultValueForSave(array $rowData, $withDefaultValue = true)
    {
        $resultAttrs = [];
    
        foreach ($this->_getProductAttributes($rowData) as $attrCode => $attrParams) {
            if ($attrParams['is_static'] || in_array($attrCode, $this->attributesToSkip)) {
                continue;
            }
    ...
}
```

For the import test, _\Magento\CatalogImportExport\Model\AbstractProductExportImportTestCase_:
```php
namespace Magento\CatalogImportExport\Model;

abstract class AbstractProductExportImportTestCase extends \PHPUnit_Framework_TestCase
{
    ...
    public static $skippedAttributes = [
    ...
    'quantity_and_stock_status',
    ];
    ...
}    
```

#### 7.2. [Important!] Check possibility to disable/enable the Out of Stock status when importing products

### 8. Fix Product model

#### 8.1. Replace 'getExtensionAttributes' method
```php
/**
 * {@inheritdoc}
 *
 * @return \Magento\Catalog\Api\Data\ProductExtensionInterface
 */
public function getExtensionAttributes()
{
    $extensionAttributes = $this->_getExtensionAttributes();
    if (!$extensionAttributes) {
        /** @var \Magento\Catalog\Api\Data\ProductExtensionInterface $extensionAttributes */
        $extensionAttributes = $this->extensionAttributesFactory->create(
            \Magento\Catalog\Api\Data\ProductInterface::class
        );
        $this->setExtensionAttributes($extensionAttributes);
    }
    return $extensionAttributes;
}
```
After replacing, we nave a problem: the _extensionAttributes_ is recreated every time the method is called.

#### 8.2. Fix 'toArray' and 'fromArray'
The entities:
* _\Magento\Catalog\Model\Product::toArray_
* _\Magento\Catalog\Model\Product::fromArray_
must be changed to get the stock inventory data from the current _StockItem_.

#### 8.3. Remove reindexing from 'afterSave'
Remove the following from the _\Magento\Catalog\Model\Product::afterSave_:
```php
if ($this->getStockData()) {
    $this->setForceReindexEavRequired(true);
}
```

### 9. Resolve problem with origin data
We have the following situation in _\Magento\Catalog\Model\Product.php<a href="https://github.com/magento/magento2/blob/develop/app/code/Magento/Catalog/Model/Product.php#L2298">#L2298</a> 
```php
/**
 * Check whether stock status changed
 *
 * @return bool
 */
private function isStockStatusChanged()
{
    $stockItem = null;
    $extendedAttributes = $this->getExtensionAttributes();
    if ($extendedAttributes !== null) {
        $stockItem = $extendedAttributes->getStockItem();
    }
    $stockData = $this->getStockData();
    return (
        (is_array($stockData))
        && array_key_exists('is_in_stock', $stockData)
        && (null !== $stockItem)
        && ($stockItem->getIsInStock() != $stockData['is_in_stock'])
    );
}
```
We need to DELETE or REFACT this code. 
So, we need to check the origin of the Stock Status value.We can solve in two ways:
1. [Recommended] Create a mechanism for tracking the origin entity data, based on _EntityStateInterface_. For this, a separate HLD is required.
2. Use origin data from StockItem like as _$stockItem-&gt;getOriginData('status')_
3. [Quick Ad Hoc] Create a simple model like this:
```php
class ProductOriginStockStatusChecker
{
    public function getValue()
    {
        // resolving from origin data or direct call to db or 
    } 
}
```

### 10. Required integration tests
#### 10.1. Create tests
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductModel\ByQuantityAndStockStatusTest
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductModel\ByStockDataTest
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductModel\ByStockItemTest
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductRepository\ByQuantityAndStockStatusTest
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductRepository\ByStockDataTest
\Magento\CatalogInventory\StockItemSave\OnProductCreate\ByProductRepository\ByStockItemTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductModel\ByQuantityAndStockStatusTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductRepository\ByStockDataTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductRepository\ByStockItemTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductRepository\ByQuantityAndStockStatusTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductRepository\ByStockDataTest
\Magento\CatalogInventory\StockItemSave\OnProductUpdate\ByProductRepository\ByStockItemTest
\Magento\CatalogInventory\StockItemSave\ByStockItemRepositoryTest

**Important:** All tests have already been created. They are available in internal magento team repository.

#### 10.2. Remove test \Magento\CatalogInventory\Api\StockItemSaveTest
#### 10.3. Update all integration tests fixtures (optional, but recommended)

### **11. Fixes in EE**
#### 11.1. Update map in ElasticSearch
\Magento\Elasticsearch\Model\Adapter\DataMapper\ProductDataMapper
\Magento\Elasticsearch\Model\Adapter\FieldMapper\ProductFieldMapper 

#### 11.2 Support (magento2ee/app/code/Magento/Support/etc/report.xml)
#### 11.3 VisualMerchandiser (magento2ee/app/code/Magento/VisualMerchandiser/etc/config.xml)