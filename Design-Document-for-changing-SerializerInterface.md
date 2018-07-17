## Table of Contents

* [Current Contract for Serialization in Magento2](#current-contract-for-serialization-in-magento2)

## Current Contract for Serialization in Magento2

Since Magento 2.2 to make Magento code more secure and prevent [PHP Object Injection, (OWASP)](https://www.owasp.org/index.php/PHP_Object_Injection) vulnerability it was decided to introduce additional abstraction layer into Magento Serialization mechanism, which would give an ability to substitute default implementation of PHP Serialization (unsafe because [exploitable](https://blog.checkpoint.com/wp-content/uploads/2016/08/Exploiting-PHP-7-unserialize-Report-160829.pdf)) in favour of JSON serialization. 
You can read more about these changes on [Magento DevDocs](https://devdocs.magento.com/guides/v2.2/extension-dev-guide/framework/serializer.html). 

The abstraction layer is represented by `SerializerInterface`:

```php
namespace Magento\Framework\Serialize;

/**
 * Interface for serializing
 *
 * @api
 * @since 100.2.0
 */
interface SerializerInterface
{
    /**
     * Serialize data into string
     *
     * @param string|int|float|bool|array|null $data
     * @return string|bool
     * @throws \InvalidArgumentException
     * @since 100.2.0
     */
    public function serialize($data);

    /**
     * Unserialize the given string
     *
     * @param string $string
     * @return string|int|float|bool|array|null
     * @throws \InvalidArgumentException
     * @since 100.2.0
     */
    public function unserialize($string);
}
```
