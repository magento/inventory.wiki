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

The current approach has been working from the ancient times (Magento 1), and most of Magento developers got used to it. So, what's wrong with it? 

Let's consider how our Integration and Web API Functional tests look like when we rely on Database generated IDs on the example of MSI (Multi Source Inventory) project.
We can't just create needed Entity in the test fixture and specify ID for it, to use this pre-specified ID to retrieve the same entity in Test. We can't predict what's ID would be specified by MySQL Auto Increment key, it depends whether you re-install database, or re-use it from the previous installation, etc. Thus, what we need to do in the test method, to retrieve the entity created in the fixture? - Correct, **search for this Entity with `getList` method specifying search criteria filters given from the fixture.**

After that we end up with next boilerplate code:
```php
/** @var SourceRepositoryInterface $sourceRepository */
$sourceRepository = Bootstrap::getObjectManager()->get(SourceRepositoryInterface::class);
/** @var SearchCriteriaBuilder $searchCriteriaBuilder */
$searchCriteriaBuilder = Bootstrap::getObjectManager()->get(SearchCriteriaBuilder::class);
/** @var SortOrderBuilder $sortOrderBuilder */
$sortOrderBuilder = Bootstrap::getObjectManager()->create(SortOrderBuilder::class);

$sortOrder = $sortOrderBuilder
    ->setField(SourceInterface::NAME)
    ->setDirection(SortOrder::SORT_ASC)
    ->create();
$searchCriteria = $searchCriteriaBuilder
    ->addFilter(SourceInterface::NAME, ['source-name-1', 'source-name-2', 'source-name-3', 'source-name-4'], 'in')
    ->addSortOrder($sortOrder)
    ->create();
/** @var \Magento\InventoryApi\Api\Data\SourceInterface[] $sources */
$sources = array_values($sourceRepository->getList($searchCriteria)->getItems());
```
