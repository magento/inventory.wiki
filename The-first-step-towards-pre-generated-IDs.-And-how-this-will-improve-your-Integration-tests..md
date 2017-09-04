Recently on the Magento DevBlog there was an [article](https://community.magento.com/t5/Magento-DevBlog/Entity-ID-Allocation-Schemes/ba-p/68316) describing pros and cons for different Entity ID Allocation strategies. 

All the authors, as well as most of the readers who left feedbacks for this article, agreed that pre-generated IDs for Magento 2 is the way to go.

But currently, Magento 2 Resource Models are strongly dependent on Database IDs auto-generation.

[Magento\Framework\Model\ResourceModel\Db\AbstractDb::isObjectNotNew(\Magento\Framework\Model\AbstractModel $object)](https://github.com/magento/magento2/blob/45896ba0f915270dbb628b29079c804f29ab4396/lib/internal/Magento/Framework/Model/ResourceModel/Db/AbstractDb.php#L749-L758)

```php
namespace Magento\Framework\Model\ResourceModel\Db;

abstract class AbstractDb extends AbstractResource
{
//...
    if ($this->isObjectNotNew($object)) {
        $this->updateObject($object);
    } else {
        $this->saveNewObject($object);
    }
//...
    /**
     * Check if object is new
     *
     * @param \Magento\Framework\Model\AbstractModel $object
     * @return bool
     */
    protected function isObjectNotNew(\Magento\Framework\Model\AbstractModel $object)
    {
        return $object->getId() !== null && (!$this->_useIsObjectNew || !$object->isObjectNew());
    }
//...
}
```

This check `$object->getId() !== null` does not allow you to specify ID for newly created entities.
