# Theory of Operation

In the desirable state, MSI will bring own scoping for Inventory configuration, which would be mapped to Magento 2 scopes (Global, Websites, Stores & Views).

MSI has next scopes:
*  Global 
*  Source Configuration (configuration of the particular warehouse or brick and mortar store)
*  SourceItem Configuration (configuration of the product located on particular Source)

Along with Source Configuration, there is also Stock configuration, which affects Salability characteristics of the Product
* Global
* Stock Configuration
* StockItem Configuration

Read more about the design of Inventory Configuration Services [here](https://github.com/magento-engcom/msi/wiki/Stock-and-Source-Configuration-design)