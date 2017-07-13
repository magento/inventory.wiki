MSI Backlog which describes the deliverable state of Multi-Source Inventory project.

As MSI considered as a community initiative project - all the work implemented along the project will belong to Magento Open Source edition (former Magento CE).

There are 3 tracks where we started investigation/design/coding:

## Source Management
* ~~Introduce new API for Source Management **(DONE during DE contribution Day - [#PR28](https://github.com/magento-engcom/magento2/pull/28))**~~
* ~~Provide Web API for Source Management **(DONE during DE contribution Day - [#PR26](https://github.com/magento-engcom/magento2/pull/26))**~~
* ~~Manage multiple sources admin UI  **(DONE - [#PR28](https://github.com/magento-engcom/magento2/pull/28) [#PR37](https://github.com/magento-engcom/magento2/pull/37) [#PR32](https://github.com/magento-engcom/magento2/pull/32))**~~
* ~~Introduce APIs for products assignment to sources. SourceItem interface and its Repository. Cover source item management scenarios with Web API tests **(DONE during UK contribution Day - [#PR38](https://github.com/magento-engcom/magento2/pull/38) [#PR36](https://github.com/magento-engcom/magento2/pull/36))**~~
* ~~Read API. Stock interface and its management **(DONE during UK contribution Day - [#PR35](https://github.com/magento-engcom/magento2/pull/35))**~~
* [Source assignment per each product Admin UI](https://github.com/magento-engcom/magento2/wiki/Source-assignment-per-Product) **(UNDER DEVELOPMENT)**
* [Product assignment per each source Admin UI](https://github.com/magento-engcom/magento2/wiki/Product-list-assignment-per-Source) **(UNDER DEVELOPMENT)**
* Sources to Stock assignment API **(UNDER DEVELOPMENT)**
* Admin UI for Sources to Stock assignment
* New indexing of Inventory and creating Virtual Aggregated Stock Items based on linkage rules
* Source to Website mapping (with possibility of mapping to custom Sales Channels)
* Control Product Stock per source and per stock. Thresholds and Notifications.
* Configuration of the Shipping Options per source
* Import/Export of products aware about Sources.
* Source Item Configuration Command API 
* Stock Item Configuration Query API 
* Indexation of StockItem Configuration (Aggregation)
* Admin UI for Source/Stock Item configuration
* Introduce Reservation API. Uppend only reservations
* Implement runtime calculation of Stock Quantity taking into account the reservations happened
* Default Source and Stock. Creation of Default Source and Stock for it
* Return Shipping address for MSI
* Store Pick-Up for different Sources support
* Add Drop Shipping support
* Create and update existing reports for multi-source control


## Shipping and Source Selection Algorithm
* Introduce extension points to current checkout flow **(UNDER DEVELOPMENT)**
* Prioritization sources for delivery products
* Shipping Rates calculation. Basic admin UI and Extension points (SPIs).
* Simplest “By Priority” Algorithm implementation 
* “Minimal delivery cost” Algorithm (Geo Positioning Based source selection) (Using ZIP addresses open database)
* Update/Change source assignment in the existing orders 
* Delivery Time Information
* Make Source Selection Algorithm to be compatible with:
  * Configurable product support
  * Bundle product support
  * Grouped product support
* Make Source Selection Algorithm to be compatible with Backorders functionality
* Multi Shipping Addresses support (?) 

## Refactoring of Catalog Inventory and integrate new APIs into M2

* Provide Integration tests covering current CatalogInventory behavior 
* Apply CQRS approach using Query Interface (StockItem) for read scenarios (front-end usage) 
* Apply CQRS approach using Command (SourceItem) for write scenarios (checkout, synchronization, import) 
* Apply CQRS approach for SourceItem configuration
* Separate sales related business logic from Catalog Inventory module
* Improve modularity of Inventory. Make it agnostic to Sales, Checkout, Quote.
* Integrate Source Selection Algorithm to Checkout process


_The initial plan is to work on **Source Management** and **Source Selection Algorithm**, and when these tracks would be ready for delivery start to integrate new Inventory solution into existing Catalog and Checkout functionality substituting CatalogInventory API we have now._