At the beginning of this week, we've merged a pull request upgrading PHPUnit version to 6.2
https://github.com/magento/magento2/blob/develop/composer.json#L77

Along with that we've updated all the Unit Tests in our code base for Magento Open Source (Community Edition)
```
magento2 iminiailo$ find ./app/code/Magento/ -type f -name "*Test.php" | wc -l
    3069
```
and Magento Commerce (Enterprise Edition)
```
magento2ee iminiailo$ find ./app/code/Magento/ -type f -name "*Test.php" | wc -l
    1176
```