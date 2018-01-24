QA
0) Repo infrastructure
1) Module for prototype. Catalog?
2) Do we nned to introduce new module?
3) Can close bulk during processing?

The main idea is creating working solution on first iteration.
It helps us to:
- possibility to immediately start implementation of base part;
- discover new issues;
- Unblock work for more sophisticated cases;

1) Introduce new



Steps:
0) Introduce new request processor for async operation

1) Configuration
1.1. async-webapi.xml
<route url="/async/V1/products" method="POST">
    <service class="Magento\Catalog\Api\SaveProductsInterface" method="execute"/>
    <resources>
        <resource ref="Magento_Catalog::products" />
    </resources>
</route>
Why do we need to intruduce <input topic="products.save" /> in web-api.xml?

1.2. communication.xml?
<topic name="products.save">
    <handler name="products.save.consumer" type="Magento\Catalog\Model\ProductConsumerInterface" method="execute"/>
</topic>
bind publishing with topic
Why do we need request field?


2) Introduce new point for processing async queries
2.1. Interface Magento\Catalog\Api\SaveProductsInterface, implementation

2.2. Operation factory (per entity) introduce
$bulkUuid = $this->identityService->generateId(); (\Magento\Framework\DataObject\IdentityGeneratorInterface)
operations: \Magento\AsynchronousOperations\Api\Data\OperationInterface
Think about DTO serealization?
Pay attention on topic_name

2.3.
$result = $this->bulkManagement->scheduleBulk($bulkUuid, $operations, $bulkDescription, $userId);
Think about \Magento\AsynchronousOperations\Model\BulkManagement::scheduleBulk exception
return $bulkUuid


3) Consumer interface Magento\Catalog\Model\ProductConsumerInterface and implementation
public function processOperations(\Magento\AsynchronousOperations\Api\Data\OperationListInterface $operationList)


4) Rest API for bulk statuses

extension attributes => external id



1.4.
magento_acknowledged_bulk - viewed bulk

