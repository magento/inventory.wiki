After you have assigned a source to stock, use the following command to perform a full reindex and flush the cache. This is required!
 
```php bin/magento indexer:reindex && php bin/magento cache:flush```