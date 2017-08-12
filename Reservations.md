## Table of Contents
* [Reservation Mechanism and its APIs](#reservation-mechanism-and-its-apis)
* [Description of Order Placement operation Step by Step](#description-of-order-placement-operation-step-by-step)
* [Reservation API](#reservation-api)

##   Reservation Mechanism and its APIs

[[MSI/admin-ui/reservations.png]]

**Reservation** - the entity responsible for reservations, created to keep inventory amount (product quantity) up-to-date. It is created to have a state between order creation and inventory deduction (deduction of specific SourceItems). At the following status, nothing is deducted from SourceItem records. Introducing Reservation entity we could be sure that we would not sell more products than we have in our inventory even if latency between order placement and order processing (deduction of specific SourceItems) is high.
Reservations are append only operations and help us to prevent blocking operations and race conditions at the time of checkout. 

## Description of Order Placement operation Step by Step

### Initial conditions. 
There are 3 physical sources: Source A, Source B, Source C and 
There is Product with SKU-1 which is stored on each of these sources in next quantity:
* SourceItem A — 20
* SourceItem B — 25
* SourceItem C — 10 

There is the only sales channel (Default Website)
For this sales channel, we create a virtual aggregated stock - Stock A and assign all existing physical sources to it. Thus, StockItem A for SKU-1 has the Quantity  20+25+10 = 55

When a customer comes to the website, the system detects Stock which should be used (in our case Website -> Stock A), in the scope of this Stock we choose StockItems for product quantity retrieval. In our case for SKU-1

### Order placement 

Let's assume customer comes to Default Website and wants to buy product SKU-1 in the amount of 30 items.

Magento needs to decide whether we can proceed a sale (do we have enough product to sell in our inventory), Quantity of SKU-1 on StockItem A is 55, _minus an aggregated quantity of all opened reservations for product SKU-1 on Stock A, plus an aggregated quantity of all closed reservations for product SKI-1 on Stock A._ In our case there are no reservations created, so the number is 0, 55 - 0 > 30, so we can proceed to checkout and place order.

At the time of order placement, the system is **agnostic** to the fact from which physical sources the qty of SKU-1 would be deducted afterward, that's why we don't use SourceItem interfaces during this process (order placement).
Also, we can't deduct Qty of StockItem A, because it's [read-only interface and represents index value](https://github.com/magento-engcom/magento2/wiki/New-Indexer-for-StockItems).
Thus, we create a Reservation for SKU-1 on Stock A in the amount of (-30) items. **Reservation creation is append-only operation**, so there are no checks and blocking operations (locks) needed.

### The currect state of the system after first order has been placed (but not yet processed):

Amount of SKU-1 on physical sources: 
* SourceItem A — 20
* SourceItem B — 25
* SourceItem C — 10

The quantity of SKU-1 on StockItem A — 55 (_has not changed_)
Reservation for SKU-1 on Stock A created in the amount of (-30) items.

While we didn't process first order yet, because of high latency, another customer comes to the website and wants to order SKU-1 in amount of 10 items.

Magento starts to follow the steps mentioned above.
Magento needs to decide whether we can proceed a sale (do we have enough product to sell in our inventory), Quantity of SKU-1 on StockItem A is 55, minus an aggregated quantity of all opened reservations for product SKU-1 on Stock A and plus an aggregated quantity of all closed reservations for product SKU-1, in our case there is an open reservation for (-30) items of SKU-1 on Stock A, 
55 - 30 = 25 > 10
Thus, we make a decision that we can proceed to checkout. 

### Binding Reservation to Order. And Order Cancellation 

We no need to bind a Reservation to Order placed (by order id, or order items), because that could introduce additional complexity and locks. Moreover we will create Reservation when RMA (Returns) would be created. Thus, Order is not the only business logic which emits the reservations.
We see Reservation as append-only operation. Like a log of commands (in Event Sourcing terms).
Our stock calculation is next: get StockItem Quantity (which represents aggregated amount among all the physical sources for the current Scope/SalesChannel) for particular SKU **minus** all created reservations for this SKU made in the same Scope/SalesChannel _(status = CREATED)_ **plus** all created reservations for this SKU made in the same Scope/SalesChannel _(status = CANCELLED)_
So, let’s imagine that Customer A bought 30 items of some product - we create a reservation for this sale.

`ReservationID - 1 , StockId - 1, SKU - SKU-1, Qty - (-30), Status - CREATED`

if the order is canceled we could just create another Reservation

`ReservationID - 2 , StockId - 1, SKU - SKU-1, Qty - (+30), Status - CANCELLED`

So, **we don't remove or modify already created reservations**, just append another one, which makes quantity correction.

So, the second reservation would neglect the 1st one
Like (-30) + 30 = 0

Because from the calculation point of view it would be easier to have both negative (<0) and positive (>0) Qty values in Reservations. Like when we placed an order -> we created Reservation with Qty **-30**,
when we processed the Order and deducted SourceItems -> we created a reservation with Qty **+30**
That will provide an efficient way of how can we get Sum of Grouped Reservations.
For example, executing this query:
```sql
select 
   SUM(r.qty) as total_reservation_qty
from 
   Reservations as r
where 
  stockId = {%id%} and sku  = {%sku%}
```
pretty simple query, and we've given total reservation qty.

if we would have always Qty > 0, we need more sophisticated logic i.e.

- process aggregation query for Open Reservation
- process aggregation query for Closed Reservation
- subtract 1. from 2.

## Reservation API

### Data Interface

```php
<?php
/**
 * Copyright © Magento, Inc. All rights reserved.
 * See COPYING.txt for license details.
 */
namespace Magento\InventoryApi\Api\Data;

use Magento\Framework\Api\ExtensibleDataInterface;
use Magento\InventoryApi\Api\Data\ReservationExtensionInterface;

/**
 * The entity responsible for reservations, created to keep inventory amount (product quantity) up-to-date.
 * It is created to have a state between order creation and inventory deduction (deduction of specific SourceItems)
 *
 * @api
 */
interface ReservationInterface extends ExtensibleDataInterface
{
    /**
     * Constants for keys of data array. Identical to the name of the getter in snake case
     */
    const RESERVATION_ID = 'reservation_id';
    const STOCK_ID = 'stock_id';
    const SKU = 'sku';
    const QUANTITY = 'quantity';
    const STATUS = 'status';

    /**#@+
     * Reservation possible statuses. Maybe make sense to intorduce extension point for Reservation Open-Close satuses
     */
    const STATUS_ORDER_CREATED = 1;    // For Order Placed
    const STATUS_RETURN_CREATED = 2;   // For RMA Placed

    const STATUS_OREDER_COMPLETE = 101; // For Order Complete
    const STATUS_OREDER_CANCELED = 102; // For Order Canceled
    const STATUS_RMA_COMPLATE = 103;    // For RMA Canceled
    /**#@-*/

    /**
     * Get Reservation id
     *
     * @return int|null
     */
    public function getReservationId();

    /**
     * Get stock id
     *
     * @param int $stockId
     * @return void
     */
    public function getStockId($stockId);

    /**
     * Get Product SKU
     *
     * @return string|null
     */
    public function getSku();

    /**
     * Get Product Qty
     *
     * @return float|null
     */
    public function getQuantity();

    /**
     * Get Reservation Status
     *
     * @return int|null
     */
    public function getStatus();

    /**
     * Set Reservation Id
     *
     * @param int $reservationId
     * @return void
     */
    public function setReservationId($reservationId);

    /**
     * Set stock id
     *
     * @param int $stockId
     * @return void
     */
    public function setStockId($stockId);
    
    /**
     * Set product SKU
     *
     * @param string $sku
     * @return void
     */
    public function setSku($sku);
    
    /**
     * Set Reservation quantity
     *
     * @param float $quantity
     * @return void
     */
    public function setQuantity($quantity);
    
    /**
     * Set Reservation status (One of self::STATUS_*)
     *
     * @param int $status
     * @return void
     */
    public function setStatus($status);

    /**
     * Retrieve existing extension attributes object
     *
     * @return \Magento\InventoryApi\Api\Data\ReservationExtensionInterface|null
     */
    public function getExtensionAttributes();

    /**
     * Set an extension attributes object
     *
     * @param \Magento\InventoryApi\Api\Data\ReservationExtensionInterface $extensionAttributes
     * @return void
     */
    public function setExtensionAttributes(ReservationExtensionInterface $extensionAttributes);
}

```

*We should to consider a possibility when we no need to expose Reservation API for WebAPI (REST and SOAP).
Currently, in Magento 2 WebAPI [imposes some restrictions for entity interfaces](https://github.com/magento/magento2/blob/develop/lib/internal/Magento/Framework/Webapi/ServiceInputProcessor.php#L189) (existence getter and setter methods).
Thus, if we would not expose Reservation entity for WebAPI (REST, SOAP) -> we could use any interface we want (don't have mandatory setter methods).
And because we agreed that Reservations are append-only immutable entities we could eliminate all the setter methods.
So, we will end-up with ReservationInterface consisting of just getter methods.
And we need to introduce `ReservationBuilderInterface` which will allow the possibility to set data into the reservation when we need to create one.
after that, we could build Reservation entity.

```php
$reservationBuilder->setStockId(1);
$reservationBuilder->setSku('sku');
$reservationBuilder->setQty(10);
$newReservation = $reservationBuilder->build();
//now we could save Reservation entity 
$reservationAppend->execute([$newReservation]);
```
Doing so, we could **ensure immutability on the level of Reservation interface**.

### Reservation Services

Append Reservation Service - used at a time when Order placed or canceled.
At this time, we create a bunch of Reservations, each one responsible for particular SKU
And add these reservations for processing.
This service _must ensure_ that client doesn't use ReservationAppend service _to update already created reservations_. Because Reservations are append-only entities.
For example, if we will use Database generated IDs, we could check the ReservationId which is passed in the scope of ReservationInterface is nullified. Or if UUIDs are used, we could check that there are no reservations with the same UUID placed already.
```php
/**
 * Command which appends reservations when order placed or canceled
 *
 * @api
 */
interface ReservationAppend
{
    /**
     * Append reservations when Order Placed (or Cancelled)
     *
     * @param Reservation[] $reservations
     * @return void
     * @throws \Magento\Framework\Exception\InputException
     * @throws \Magento\Framework\Exception\CouldNotSaveException
     */
    public function execute(array $reservations);
}

```

Next service used inside the StockItem entity and helps get precise Qty of Product available for sale.
Because the source qty (quantity of product in particular brick and mortar store or warehouse) would be deducted just when the order would be processed there is a possibility of latency (delay), between order placement and order processing. Thus, we need to use opened Reservations to get a precise Qty of Stock availability.
```php

/**
 * Command which returns Reservation by Product SKU and Stock
 *
 * @api
 */
interface GetReservationsForProduct
{
    /**
     * Get Reservations for given SKU in a given Stock
     *
     * @param string $sku
     * @param int $stockId
     * @return Reservations[]
     */
    public function execute($sku, $stockId);
}

```
### Removal of processed Reservations

At the time of StockItem re-indexation it's too late to clear/complete open Reservations. Because StockItem index accepts SourceItem records which were updated as the result of Source Selection Algorithm. And it's impossible to detect in which scope (sales channel/stock id) the order has been placed. Thus, it's impossible to decide which Reservations should be complete, because Reservation created in the scope of stock_id (which is absent at this moment, Source could be assigned to More than 1 Stock).

That's why we need to complete reservations at the Order processing time, when we processed the Order and got a result from Source Selection Algorithm (sources from which we need to fulfill the order placed, and the precise quantity of SKUs we need to deduct from the SourceItems). 

As reservations are append-only operations it's proposed not to modify status of created Reservation, but add another reservation which neglects already existing Reservation (like in the example above -30 +30 = 0).
That's why it's proposed to introduce OPENNING and CLOSING Reservation statuses for each business use cases.
```
Reservation for ORDER PLACED -> Reservation for ORDER COMPLETE
Reservation for ORDER PLACED -> Reservation for ORDER CANCELED
Reservation for RETURN (RMA) PLACED -> Reservation for RETURN (RMA) COMPLETE
```

For Opening Statuses it's proposed to use Integer values **below 100**. For example, 
Reservation for ORDER PLACED - 1
Reservation for RETURN (RMA) PLACED - 2
For Closing Statuses it's proposed to use Integer values **above 100**. For example, 
Reservation for ORDER COMPLETE - 101
Reservation for ORDER CANCELED - 102
Reservation for RETURN (RMA) COMPLETE - 103

Idea is to clear reservation table (if needed) to prevent overloading finding Complete reservations (those one which were initially opened and then closed. So, we have a pair of reservations with one of Opening and Closing statuses accordingly).

Launching a script periodically we could find such pairs and remove them from the table not affecting the calculation.
```sql
select 
   MAX(r.status) as grouped_status, group_concat(reservation_id) as reservations
from 
   Reservations as r
group by
   stock_id, sku, qty
having
   grouped_status > 100
```
After executing this query we will get completed pairs in the **reservations**. Which then could be deleted from the reservations table. 
It doesn't matter how fast is above query (how much time take to proceed one), because it's launched for service purposes only to remove unneeded reservations.
