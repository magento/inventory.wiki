MSI Backlog which describes the deliverable state of Multi-Source Inventory project.

**See current status on the [Project Board for Milestone 2 on ZenHub](https://app.zenhub.com/workspace/o/magento-engcom/msi/boards?milestones=MSI%20Part%20II%232018-08-31,MSI%20Part%20II%232018-10-22&filterLogic=any&activeFilters=milestones&repos=91593797)**

As MSI considered as a community-driven project - all the work implemented along the project will belong to Magento Open Source edition (former Magento CE).

There are 3 Milestones where we started investigation/design/coding:

## Table of Contents
* [Milestone 1, Minimal Viable Product](#mls1)
* [Milestone 2, Preparation for 2.3.0 Magento Release](#mls2)
* [Milestone 3, New Inventory Configuration, B2B, Elasticsearch](#mls3)
* [Milestone 4, Rest of Product Backlog](#mls4)


###### MLS1
## Milestone 1: MSI MVP (Minimal Viable Product) 1st of June, 2017 - 19th of June, 2018
![100% Complete](http://progressed.io/bar/100?title=MVP%20Progress)

_Story Size Estimation: S=1, M=3, L=10, XL=20_

See **MLS1** [Burndown report on ZenHub](https://app.zenhub.com/workspace/o/magento-engcom/msi/reports?report=burndown&milestoneId=2527850) **(COMPLETE)**

| Status | Estimate | Story | PR(s) | Open Tickets | Zenhub Epic | 
| :-------------: | :-------------: | :------------- | ---------| ---------| ---------| 
| ✅ | 1 | Introduce new API for Source Management | [28](https://github.com/magento-engcom/magento2/pull/28) | | |
| ✅ | 1 | Provide Web API for Source Management | [26](https://github.com/magento-engcom/magento2/pull/26) | | |
| ✅ | 3 | Manage multiple sources admin UI | [28](https://github.com/magento-engcom/magento2/pull/28), [37](https://github.com/magento-engcom/magento2/pull/37), [32](https://github.com/magento-engcom/magento2/pull/32)| | |
| ✅ | 3 | Introduce APIs for products assignment to sources. SourceItem interface and its Repository. Cover source item management scenarios with Web API tests | [38](https://github.com/magento-engcom/magento2/pull/38), [36](https://github.com/magento-engcom/magento2/pull/36) | | |
| ✅ | 1 | Read API. Stock interface and its management | [35](https://github.com/magento-engcom/magento2/pull/35) | | |
| ✅ | 3 | [Source assignment per each product Admin UI](https://github.com/magento-engcom/magento2/wiki/Source-assignment-per-Product) | | | |
| ✅ | 1 | Sources to Stock assignment API | [39](https://github.com/magento-engcom/magento2/pull/39) | | |
| ✅ | 1 | Admin UI for Sources to Stock assignment | [39](https://github.com/magento-engcom/magento2/pull/39) | | |
| ✅ | 1 | Cover with WEB API all existing scenarios for SourceItem and Source to Stock linkage | [53](https://github.com/magento-engcom/magento2/pull/53) | | |
| ✅ | 3 | [New indexing of Inventory and creating Virtual Aggregated Stock Items based on linkage rules](https://github.com/magento-engcom/magento2/wiki/New-Indexer-for-StockItems) | [49](https://github.com/magento-engcom/magento2/pull/49) | | |
| ✅ | 10 | [Introduce Reservation API. Append only reservations](https://github.com/magento-engcom/magento2/wiki/Reservations) | [64](https://github.com/magento-engcom/magento2/pull/64) | | |
| ✅ | 3 | [Implement runtime calculation of Stock Quantity taking into account the reservations happened](https://github.com/magento-engcom/msi/wiki/Reservations#services-used-during-checkout) | [94](https://github.com/magento-engcom/msi/pull/94) | | |
| ✅ | 3 | [Implement Reservation Clean-Up](https://github.com/magento-engcom/msi/wiki/Reservations#removal-of-processed-reservations) | [94](https://github.com/magento-engcom/msi/pull/94) | | |
| ✅ | 3 | [Default Source and Stock. Creation of Default Source and Stock for it. Including admin UI](https://github.com/magento-engcom/msi/wiki/The-Concept-of-Default-Source-and-Domain-Driven-Design) | [113](https://github.com/magento-engcom/msi/pull/113), [121](https://github.com/magento-engcom/msi/pull/121), [118](https://github.com/magento-engcom/msi/pull/118), [122](https://github.com/magento-engcom/msi/pull/122), [126](https://github.com/magento-engcom/msi/pull/126) | | |
| ✅  | 10 | Import/Export of Sources (new functionality + admin UI) | [147](https://github.com/magento-engcom/msi/pull/147), [116](https://github.com/magento-engcom/msi/pull/116) | | |
| ✅ | 3 | Add Drop Shipping support | | | |
| ✅ | 3 | Make Stock calculation and check availability services to support Backorders functionality | [156](https://github.com/magento-engcom/msi/pull/156) | | |
| ✅ | 3 | Multi Dimensional Index for Stock Inventory. Add support to invalidate all dimensions/some dimensions/partial update | [141](https://github.com/magento-engcom/msi/pull/141) | | |
| ✅ | 1 | Stock to Website mapping (with possibility of mapping to custom Sales Channels) | | | |
| ✅ | 3 | Add Stock/Website mapping UI | [168](https://github.com/magento-engcom/msi/pull/168), [173](https://github.com/magento-engcom/msi/pull/173) | | |
| ✅ | 1 | Stock Removal. Throw an exception and allow to delete just unassigned stocks | [171](https://github.com/magento-engcom/msi/pull/171) | | |
| ✅ | 1 | Website creation. We should assign Default stock to newly created website. | [165](https://github.com/magento-engcom/msi/pull/165) | | |
| ✅ | 3 | Add new index on Reservation which will update both OLD StockItem::Qty and StockStatus::Qty  | [170](https://github.com/magento-engcom/msi/pull/170) | | |
| ✅ | 3 | Migration M1.X, M2.1.X -> MSI  |  [198](https://github.com/magento-engcom/msi/pull/198)| | |
| ✅ | 1 | Import/Export of products aware of Sources  | [211](https://github.com/magento-engcom/msi/pull/211) | | |
| ✅ | 3 | Adapt OLD Cataloginventory StockItem to work through new Inventory interfaces  | [198](https://github.com/magento-engcom/msi/pull/198) | | |
| ✅ | 3 | Adapt OLD Cataloginventory StockStatus to work through new Inventory interfaces  | [198](https://github.com/magento-engcom/msi/pull/198) | | |
| ✅ | 3 | Checkout adaptation. Adapt CatalogInventory\StockItem configuration for Multi-Source purposes | | | |
| ✅ | 3 | Substitute stock deduction on current checkout flow with Reservation placement. Async stock deduction | [295](https://github.com/magento-engcom/msi/pull/295) | | |
| ✅ | 3 | Admin part (order in admin panel). Substitute stock deduction in admin panel with Reservation placement |    
| ✅  | 3 | Introduce Source Selection Algorithm extension point | | | |
| ✅  | 3 | Add Source Code attribute, to provide an ability not to depend on internal Magento surrogate identity (SourceId). Fix Product and SourceItem import/export functionality, which currently use SourceId (Added to MVP backlog by request of Mark)  | [307](https://github.com/magento-engcom/msi/pull/307), [298](https://github.com/magento-engcom/msi/pull/298) | | |
| ✅ | 3 | Add Source Delivery awareness to Order page  | [315](https://github.com/magento-engcom/msi/pull/315) | [Tickets](https://github.com/magento-engcom/msi/labels/Add%20Source%20Delivery%20awareness%20to%20Order%20page) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/383)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/383) |
| ✅ | 1 | Run Source Selection Algo by request on Order page | | [Tickets](https://github.com/magento-engcom/msi/labels/Run%20Source%20Selection%20Algo%20by%20request%20on%20Order%20page) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/402)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/402) |
| ✅ | 3 | Adapt Returns (SalesInventory). All returns should happen on Default Source | | [Tickets](https://github.com/magento-engcom/msi/labels/Adapt%20Returns%20%28SalesInventory%29.%20All%20returns%20should%20happen%20on%20Default%20Source) | [Epic](https://github.com/magento-engcom/msi/issues/377) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/377) |
| ✅ | 3 | Low Stock Notifications to Merchant on the level of source.  | [321](https://github.com/magento-engcom/msi/pull/321) | [Tickets](https://github.com/magento-engcom/msi/labels/Low%20Stock%20Notifications%20to%20Merchant%20per%20source) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/378) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/378) |
| ✅ | 1 | Product Alert for Customers on the level of stock [Product Alert](http://docs.magento.com/m1/ce/user_guide/catalog/inventory-product-alert.html)). | | [Tickets](https://github.com/magento-engcom/msi/labels/Product%20Alert%20for%20Customers%20on%20the%20level%20of%20stock) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/486) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/486) |
| ✅ | 1 | Update Low Stock Report  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/381) |
| ✅ | 5 | Adapt OLD CatalogInventory all other APIs  | [269](https://github.com/magento-engcom/msi/pull/269), [304](https://github.com/magento-engcom/msi/pull/304) | [Tickets](https://github.com/magento-engcom/msi/issues?q=is%3Aissue+is%3Aopen+label%3A"Adapt+OLD+CatalogInventory+all+other+APIs") | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/382)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/382) |
| ✅ | 5 | Inventory Catalog Search | | [Tickets](https://github.com/magento-engcom/msi/labels/InventoryCatalogSearch) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/487)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/487) |
| ✅ | 5 | Shopping Cart Update  | | [Tickets](https://github.com/magento-engcom/msi/labels/InventoryCatalogSearch) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/487)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/487) |
| ✅ | 3 | Simplest “By Priority” Algorithm implementation  | | [Tickets](https://github.com/magento-engcom/msi/issues?q=is%3Aissue+is%3Aopen+label%3A"Simplest+“By+Priority”+Algorithm+implementation") | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/384)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/384) |
| ✅ | 1 | Processing of different order statuses. Reorder (close Reservation, create new Reservation)  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/403)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/403) |
| ✅ | 1 | Processing of different order statuses. Cancel Order, Partial cancel   | | [Tickets](https://github.com/magento-engcom/msi/labels/Processing%20of%20different%20order%20statuses.%20Cancel%20Order%20Partial%20cancel) | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/404)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/404) |
| ✅ | 1 | Change qty on Invoice step of Order page  | | [Tickets](https://github.com/magento-engcom/msi/issues?q=is%3Aissue+is%3Aopen+label%3A"Change+qty+on+Invoice+step+of+Order+page") | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/431)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/431) |
| ✅ | 1 | Adapt All cache invalidation taking into account new extension points (new Inventory APIs)  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/461)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/461) |
| ✅ | 3 | Make Source Selection Algorithm to be compatible with: Configurable product  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/457)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/404)|
| ✅ | 3 | Update/Change source assignment in the existing orders   | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/460) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/460) |
| ✅| 10 | Add MSI content to Merchant documentation  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/543) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/543) |
| ✅| 10 | Basic MFTF Test Coverage  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/450) ![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/450) |

###### MLS2
## Milestone 2: Preparation for 2.3.0 Magento release, Group product type support, Mass Inventory re-assignment. Stabilization. 13th of July, 2018 - 16th of November, 2018. 
![100% Complete](http://progressed.io/bar/100?title=MVP%20Progress)

_Story Size Estimation: S=1, M=3, L=10, XL=20_

See **MLS2** [Burndown report on ZenHub](https://app.zenhub.com/workspace/o/magento-engcom/msi/reports?report=burndown&milestoneId=2527851) **(COMPLETE)**

| Status | Estimate | Story | PR(s) | Open Tickets | Zenhub Epic | 
| :-------------: | :-------------: | :------------- | ---------| ---------| ---------| 
| ✅ | **L** | Add Support of Multi-Sourcing for Grouped product |  | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1488)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1488) |
| ✅ | **L** | Mass Inventory action (re-assign Source Items from/to different sources) |  | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/863)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/863) |
| ✅| **S** | Support Negative Threshold for Backorder functionality |  | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1370)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1370) |
| ✅| **L** | Prepare MSI for 2.3 Magento Release |  | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1493)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1493) |


###### MLS3
## Milestone 3: New Inventory Configuration, Full B2B support, Elasticsearch support, Distance Based Algorithm
![57% Complete](http://progressed.io/bar/57?title=MLS3%20Progress)

| Status | Estimate | Story | PR(s) | Open Tickets | Zenhub Epic | 
| :-------------: | :-------------: | :------------- | ---------| ---------| ---------| 
|  | **L** | Source Item Configuration API | [1553](https://github.com/magento-engcom/msi/pull/1553) | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1491)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1491) |
|  | **XL** | Stock Item Configuration API | [1553](https://github.com/magento-engcom/msi/pull/1553) | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1486)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1486) |
|  | **M** | Full support of Multi-Sourcing in B2B edition  | | |  |
|  ✅ | **M** | Full support of Multi-Sourcing for Elasticsearch adapter  | | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1890)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1890) |
|  | **XL** | Add Support of Multi-Sourcing for Bundle product | | |  |
| ✅ | **L** | “Minimal delivery cost” Algorithm (Geo Positioning Based source selection) (Using ZIP addresses open database) | [1866](https://github.com/magento-engcom/msi/pull/1866) | | [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/1991)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/1991)|
|  | **XL** | MFTF Test Coverage of S0/S1 scenarious  | | |  |
|  | **XL** | Store pickup support for Multi-Source Inventory |  | | |
| ✅ | **L** | Performance Improvements | [1937](https://github.com/magento-engcom/msi/pull/1937) |  | |
| ✅ | **L** | CLI tools for fixing corrupted reservations which affect Salable Quantity calculation |  |
| ✅ | **S** | MSI + Product GraphQL API integration |  | | |
| ✅ | **M** | Export aggregated stock data (Salable quantities and Stock status) |  | | |
|  | **S** | Add ability to specify that Source has some type (aka Dropshipper) to apply it for source selection |  | | |

###### MLS4
## Product Backlog (Further Milestones)
![0% Complete](http://progressed.io/bar/0?title=MLS4%20Progress)

_Story Size Estimation: S=1, M=3, L=10, XL=20_

| Status | Estimate | Story | PR(s) | Open Tickets | Zenhub Epic | 
| :-------------: | :-------------: | :------------- | ---------| ---------| ---------| 
|  | **M** | Add an ability to assign additional sources to Default Stock (has dependencies on Bundle and Grouped product support) |  | | |
|  | **M** | Make Default Source/Stock switchable (has dependencies on Bundle and Grouped product support) |  | | |
|  | **M** | Reservation on the level of Source |  | | |
|  | **M** | Stock Reservation by time (Shopping Cart reservation by time) |  | | |
|  | **M** | Performance improvements, cover MSI with PAT scenarious |  | | |
|  | **M** | Drop existing CatalogInventory index and fully substitute it with new one provided by MSI (has dependencies on Bundle and Grouped product support)  | | |  |


* Eliminate EE functionality of ScalableInventory [Epic](https://app.zenhub.com/workspace/o/magento-engcom/msi/issues/400)![Progress](https://l6znmltsgj.execute-api.us-east-1.amazonaws.com/Prod/progress/width/50/repository/91593797/epic/400) **(S)** _(moved from MLS1)_
* Configuration of the Shipping Options per source  **(M)** _(moved from MLS1)_
* [Product assignment per each source Admin UI](https://github.com/magento-engcom/magento2/wiki/Product-list-assignment-per-Source) **(M)** **(Postponed)**
* ~~Delivery Time Information~~ **(REMOVED FROM SCOPE)** **(M)**
* Improve modularity of Inventory. Make it agnostic to Sales, Checkout, Quote.  **(M)**
* Integrate Source Selection Algorithm to Checkout process  **(XL)**
