MSI Backlog which describes the deliverable state of Multi-Source Inventory project.

As MSI considered as a community initiative project - all the work implemented along the project will belong to Magento Open Source edition (former Magento CE).

There are 3 tracks where we started investigation/design/coding:

## Source Management
* Introduce new API for Source Management **(DONE during DE contribution Day - [#PR28](https://github.com/magento-engcom/magento2/pull/28))**
* Provide Web API for Source Management **(DONE during DE contribution Day - [#PR26](https://github.com/magento-engcom/magento2/pull/26))**
* Manage multiple sources admin UI  **(DONE - [#PR28](https://github.com/magento-engcom/magento2/pull/28) [#PR37](https://github.com/magento-engcom/magento2/pull/37) [#PR32](https://github.com/magento-engcom/magento2/pull/32))**
* Introduce APIs for products assignment to sources. SourceItem interface and its Repository. Cover source item management scenarios with Web API tests **(DONE during UK contribution Day - [#PR38](https://github.com/magento-engcom/magento2/pull/38) [#PR36](https://github.com/magento-engcom/magento2/pull/36))**
* Read API. Stock interface and its management **(DONE during UK contribution Day - [#PR35](https://github.com/magento-engcom/magento2/pull/35))**
* Source assignment per each product Admin UI **(UNDER DEVELOPMENT)**
* Product assignment per each source Admin UI **(UNDER DEVELOPMENT)**
* Sources to Stock assignment API **(UNDER DEVELOPMENT)**
* Admin UI for Sources to Stock assignment
* New indexing of Inventory and creating Virtual Aggregated Stock Items based on linkage rules
* Source to Website mapping (with possibility of mapping to custom Sales Channels)
* Control Product Stock per source and per stock. Thresholds and Notifications.
* Configuration of the Shipping Options per source
* Import/Export of products aware about Sources.
* Sale process (Order, Invoice)
* Return Shipping address for MSI
* Store Pick-Up
* Create and update existing reports for multi-source control
