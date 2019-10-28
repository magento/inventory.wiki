This document is a collection of known Performance-related issues for Magento Inventory (MSI) and recommended ways to fix, target releases and other relevant information.

| Issue       | Solution    |Release|
| ----------- | ----------- | ----------- |
|[Price indexer fails on installations with large catalogs](https://github.com/magento/inventory/issues/2210)|[PR #2336](https://github.com/magento/inventory/pull/2336)|1.1.3|
|Large response times for Catalog-related scenarios on websites running default source and stock combination on storefront and admin|[PR #2350](https://github.com/magento/inventory/pull/2350)|1.1.3|
|[Large number of duplicate database queries on Checkout-related scenarios on storefront](https://github.com/magento/inventory/issues/2496)|[Commit ad57569](https://github.com/magento/inventory/commit/ad57569792551b58d22e169ed536da4ac22a0f2d)|Next|
|Multiple redundant `SHOW TABLES` queries in Catalog and Checkout related scenarios|[PR #2561](https://github.com/magento/inventory/pull/2561)|Next|
