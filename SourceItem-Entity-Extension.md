## Table of Contents
* [Overview](#overview)
* [Request for Extension](#request-for-sourceitem-extension)
* [SourceItem entity representation](#sourceitem-entity-representation)
* [Recommendation how is better to extend SourceItem entity](recommendation-how-better-to-extend-sourceitem-entity)

## Overview

This document describes general recommendations on how entities introduced in the scope of Magento MSI (Source, Stock, SourceItem, StockSourceLink etc.) could be extended with additional attributes via an example of the SourceItem entity representing a particular amount of Products in dedicated Source (warehouse).


## Request for SourceItem Extension
 
>Hi Igor.
We had a meeting with your regarding MSI not long time ago.
I have one general question
In case we need to add some additional attributes to source items
i.e. expected_date, item_location(aisle/shelve), etc
What is preferable approach from your point of view:
>1) Add this columns to inventory_source_item table and extend existing interfaces
>2) Create new table inventory_source_item_attributes and create new interfaces that will work with that newly created entity
>
>and also what will be preferable approach of import/export:
>
>1) separate CSV
>2) add new attributes into existing CSV for source items

## SourceItem entity representation

First of all, let's look at the declaration of [SourceItemInterface](https://github.com/magento-engcom/msi/blob/8f8a2df59e075ad0b30676c681707a354f77733a/app/code/Magento/InventoryApi/Api/Data/SourceItemInterface.php):
```php
namespace Magento\InventoryApi\Api\Data;

use Magento\Framework\Api\ExtensibleDataInterface;

/**
 * Represents amount of product on physical storage
 * Entity id getter is missed because entity identifies by compound identifier (sku and source_code)
 *
 * Used fully qualified namespaces in annotations for proper work of WebApi request parser
 *
 * @api
 */
interface SourceItemInterface extends ExtensibleDataInterface
{
    /**#@+
     * Constants for keys of data array. Identical to the name of the getter in snake case
     */
    const SKU = 'sku';
    const SOURCE_CODE = 'source_code';
    const QUANTITY = 'quantity';
    const STATUS = 'status';
    /**#@-*/

    /**#@+
     * Source items status values
     */
    const STATUS_OUT_OF_STOCK = 0;
    const STATUS_IN_STOCK = 1;
    /**#@-*/

    /**
     * Get source item sku
     *
     * @return string|null
     */
    public function getSku();

    /**
     * Set source item sku
     *
     * @param string|null $sku
     * @return void
     */
    public function setSku($sku);

    /**
     * Get source code
     *
     * @return string|null
     */
    public function getSourceCode();

    /**
     * Set source code
     *
     * @param string|null $sourceCode
     * @return void
     */
    public function setSourceCode($sourceCode);

    /**
     * Get source item quantity
     *
     * @return float|null
     */
    public function getQuantity();

    /**
     * Set source item quantity
     *
     * @param float|null $quantity
     * @return void
     */
    public function setQuantity($quantity);

    /**
     * Get source item status (One of self::STATUS_*)
     *
     * @return int|null
     */
    public function getStatus();

    /**
     * Set source item status (One of self::STATUS_*)
     *
     * @param int|null $status
     * @return int
     */
    public function setStatus($status);

    /**
     * Retrieve existing extension attributes object
     *
     * Null for return is specified for proper work SOAP requests parser
     *
     * @return \Magento\InventoryApi\Api\Data\SourceItemExtensionInterface|null
     */
    public function getExtensionAttributes();

    /**
     * Set an extension attributes object
     *
     * @param \Magento\InventoryApi\Api\Data\SourceItemExtensionInterface $extensionAttributes
     * @return void
     */
    public function setExtensionAttributes(SourceItemExtensionInterface $extensionAttributes);
}

```
Here are attributes:
- SKU - represents product SKU
- SourceCode - the reference to Source where the product located
- Quantify - the number of products located on particular Source 
- Status - status per Source (In Stock / Out of Stock) describing whether we can fulfill orders from this Source.
- getExtensionAttributes/setExtensionAttributes - methods preserved for extension Data Interface with custom attributes

## Recommendation how better to extend SourceItem entity