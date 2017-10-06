MSI Backlog which describes the deliverable state of Multi-Source Inventory project.

As MSI considered as a community initiative project - all the work implemented along the project will belong to Magento Open Source edition (former Magento CE).

## Overall Project Progress
![14% Complete](http://progressed.io/bar/14?title=M1%20Progress)  

There are 3 Milestones where we started investigation/design/coding:

## Milestone 1: Source Management / Stock Management / Stock Calculation 
![34% Complete](http://progressed.io/bar/34?title=M1%20Progress)  

_Story Size Estimation: S=1, M=3, L=10, XL=20_
* ~~Introduce new API for Source Management **(DONE during DE contribution Day - [#PR28](https://github.com/magento-engcom/magento2/pull/28))**~~ **(S)**
* ~~Provide Web API for Source Management **(DONE during DE contribution Day - [#PR26](https://github.com/magento-engcom/magento2/pull/26))**~~ **(S)**
* ~~Manage multiple sources admin UI  **(DONE - [#PR28](https://github.com/magento-engcom/magento2/pull/28) [#PR37](https://github.com/magento-engcom/magento2/pull/37) [#PR32](https://github.com/magento-engcom/magento2/pull/32))**~~ **(M)**
* ~~Introduce APIs for products assignment to sources. SourceItem interface and its Repository. Cover source item management scenarios with Web API tests **(DONE during UK contribution Day - [#PR38](https://github.com/magento-engcom/magento2/pull/38) [#PR36](https://github.com/magento-engcom/magento2/pull/36))**~~  **(M)**
* ~~Read API. Stock interface and its management **(DONE during UK contribution Day - [#PR35](https://github.com/magento-engcom/magento2/pull/35))**~~  **(S)**
* ~~[Source assignment per each product Admin UI](https://github.com/magento-engcom/magento2/wiki/Source-assignment-per-Product) **(DONE)**~~  **(M)**
* ~~Sources to Stock assignment API **(DONE)**~~  **(S)** [#PR39](https://github.com/magento-engcom/magento2/pull/39)
* ~~Admin UI for Sources to Stock assignment  **(DONE)**~~ **(S)** [#PR39](https://github.com/magento-engcom/magento2/pull/39)
* ~~Cover with WEB API all existing scenarious for SourceItem and Source to Stock linkage~~  **(DONE)** [#PR53](https://github.com/magento-engcom/magento2/pull/53) **(M)** 
* ~~[New indexing of Inventory and creating Virtual Aggregated Stock Items based on linkage rules](https://github.com/magento-engcom/magento2/wiki/New-Indexer-for-StockItems)~~ **(DONE)** [#PR49](https://github.com/magento-engcom/magento2/pull/49) **(M)**
* ~~[Introduce Reservation API. Append only reservations](https://github.com/magento-engcom/magento2/wiki/Reservations)~~ **(DONE)** **(L)** [#PR64](https://github.com/magento-engcom/magento2/pull/64)
* ~~[Implement runtime calculation of Stock Quantity taking into account the reservations happened](https://github.com/magento-engcom/msi/wiki/Reservations#services-used-during-checkout)~~ **(DONE)**  **(M)**
* [Implement Reservation Clean-Up](https://github.com/magento-engcom/msi/wiki/Reservations#removal-of-processed-reservations) **(IN PROGRESS)**  **(M)**
* [Default Source and Stock. Creation of Default Source and Stock for it. Including admin UI](https://github.com/magento-engcom/msi/wiki/The-Concept-of-Default-Source-and-Domain-Driven-Design) **(IN PROGRESS)** **(M)**
* Import/Export of Sources (new functionality + admin UI). **(IN PROGRESS)** **(L)**
* [Product assignment per each source Admin UI](https://github.com/magento-engcom/magento2/wiki/Product-list-assignment-per-Source) **(M)**
* Stock to Website mapping (with possibility of mapping to custom Sales Channels) **(S)**
* Control Product Stock per source and per stock. Thresholds and Notifications. **(M)**
* Configuration of the Shipping Options per source **(M)**
* Import/Export of products aware about Sources.  **(S)**
* Source Item Configuration Command API **(L)**
* Stock Item Configuration Query API **(L)**
* Indexation of StockItem Configuration (Aggregation) **(M)**
* Make Stock calculation and check availability services to support Backorders functionality **(M)**
* Admin UI for Source/Stock Item configuration **(M)**
* Return Shipping address for MSI **(S)**
* ~~Store Pick-Up for different Sources support~~ **(REMOVED FROM SCOPE)** **(M)**
* Add Drop Shipping support **(M)**
* Create and update existing reports for multi-source control **(M)**


## Milestone 2: Shipping and Source Selection Algorithm
![0% Complete](http://progressed.io/bar/0?title=M2%20Progress)  

_Story Size Estimation: S=1, M=3, L=10, XL=20_
* Introduce extension points to current checkout flow **(L)**
* Prioritization sources for delivery products **(M)**
* Shipping Rates calculation. Basic admin UI and Extension points (SPIs). **(M)**
* Simplest “By Priority” Algorithm implementation **(M)**
* “Minimal delivery cost” Algorithm (Geo Positioning Based source selection) (Using ZIP addresses open database) **(L)**
* Update/Change source assignment in the existing orders **(M)**
* ~~Delivery Time Information~~ **(REMOVED FROM SCOPE)** **(M)**
* Make Source Selection Algorithm to be compatible with:
  * Configurable product support **(M)**
  * Bundle product support **(S)**
  * Grouped product support **(S)**
* Make Source Selection Algorithm to be compatible with Backorders functionality **(M)**
* Multi Shipping Addresses support (?) **(M)**

## Milestone 3: Refactoring of Catalog Inventory and integrate new APIs into M2
![0% Complete](http://progressed.io/bar/0?title=M3%20Progress)  

_Story Size Estimation: S=1, M=3, L=10, XL=20_
* Provide Integration tests covering current CatalogInventory behavior **(L)**
* Apply CQRS approach using Query Interface (StockItem) for read scenarios (front-end usage)  **(XL)**
* Apply CQRS approach using Command (SourceItem) for write scenarios (checkout, synchronization, import)  **(XL)**
* Apply CQRS approach for SourceItem configuration  **(XL)**
* Separate sales related business logic from Catalog Inventory module **(M)**
* Improve modularity of Inventory. Make it agnostic to Sales, Checkout, Quote.  **(M)**
* Integrate Source Selection Algorithm to Checkout process  **(M)**

_The initial plan is to work on **Source Management** and **Source Selection Algorithm**, and when these tracks would be ready for delivery start to integrate new Inventory solution into existing Catalog and Checkout functionality substituting CatalogInventory API we have now._