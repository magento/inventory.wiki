## Table of Contents
* [CQRS in Source and Stock APIs](#cqrs-in-source-and-stock-apis)

## CQRS in Source and Stock APIs 

The main technical concept we follow in MSI arhitecture is to segregate Command and Query APIs. 
In our case the role of Query APIs plays StockItem related interfaces and services, as the StockItem entity is an aggregated indexed data among the physical locations (Sources), so that StockItem data is calculated based on the data we have per Source level. 
This concept has been used for Quantity and Salability status calculation, that's why Magento front-end which works only with Stock Services (i.e. `IsProductSalableInterface`, `IsProductSalableForRequestedQtyInterface`, `GetProductSalableQtyInterface`) is agnostic to the fact whether Magento is Single or Multi-Source under the hood, and the number of sources from which given Stock consists of don't affect the system performance.
You can get more details about this concept from [video of CQRS and EventSourcing webinar](https://www.youtube.com/watch?v=K1jLOiIXL2M) 