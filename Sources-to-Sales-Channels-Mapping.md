##### Table of Contents  
* [Description](#description)  
* [Reservation Example](#reservation)
* [Diagram of Relationship](#diagram)
* [Draft of Interfaces](#interfaces_draft)
* [Single Stock Example](#single_stock_example)

<a name="description"/>
Merchant should have an ability to map existing physical sources to some particular sales channels. The most appropriate sales channel example in Magento is Website. But that's not the only option, for example, for B2B merchants Customer Group could be considered a sales channel, or Country/State etc.
Thus we need to provide an ability on the level of API to make this kind of mapping.

<a name="reservation"/>
[[MSI/admin-ui/reserved-stock.jpeg]]

<a name="deagram"/>
## Diagram of relationship

[[MSI/admin-ui/sales_channel_diagram.png]]

<a name="interfaces_draft"/>
##  Draft of Interfaces

```php
/**
 * Aggregated Stock
 * Stock would be used on Front-End to show final Stock Quantity
 **/
interface Stock
{
	public function getStockId();

    public function getStockName();
}


/**
 * Aggregation of physical sources and creation of virtual stock 
 * based on this aggregation
**/
interface StockSourceLink
{
	public function getStockId();

	public function getSourceId();
}



/**
 * Representation of Sales Channel a.k.a Website or CustomerGroup 
 **/
interface SalesChannel 
{
    public function getEntityId(); // Surrogate key

    public function getSalesChannelId(); // represents concrete Sales Channel Id, for example, website_id - 1

	public function getType(); // "WEBSITE" | "COUNTRY" | "CUSTOMER_GROUP"
}


/**
 * Interface to assign specific stock to particular sales channel
 **/
interface StockSalesChannelLink
{
	public function getStockId();

	public function getSalesChannelEntityId(); // there should not be more than ONE sales channel with particular ID value 
}
```

<a name="single_stock_example"/>
##  Single Stock Example

```php
interface Stock
{
    public function getStockId();   // 1

    public function getStockName(); // "Single Stock"
}

interface StockSourceLink
{
    public function getStockId();  // 1

    public function getSourceId(); // 1
}

interface SalesChannel 
{
    public function getEntityId();       // 1

    public function getSalesChannelId(); // website_id - 1

    public function getType();           // "WEBSITE" 
}

interface StockSalesChannelLink
{
    public function getStockId();              // 1

    public function getSalesChannelEntityId(); // 1 
}
```