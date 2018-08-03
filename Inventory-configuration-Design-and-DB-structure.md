# Theory of Operation

In the desirable state, MSI will bring own scoping for Inventory configuration, which would be mapped to Magento 2 scopes (Global, Websites, Stores & Views).

MSI has next scopes:
* Global 
* Source Configuration (configuration of the particular warehouse or brick and mortar store)
* SourceItem Configuration (configuration of the product located on particular Source)

Currently, we identified just 2 Source level configurations: `Notify the Quantity Below` (Sets the quantity of Product per Soruce that triggers a Quantity Below notification), `Backorders` (specified on the level of Source and calculatable on the level of Stock based on all Source level configurations assigned to a Stock)

Along with Source Configuration, there is also Stock configuration, which affects Salability characteristics of a Product
* Global
* Stock Configuration
* StockItem Configuration

Read more about the design of Inventory Configuration Services [here](https://github.com/magento-engcom/msi/wiki/Stock-and-Source-Configuration-design)