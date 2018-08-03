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

Global Inventory configurations accessible via (Stores -> Configuration -> Catalog -> Inventory) should contan just Global Stock configuration options:

![](https://i.imgur.com/1UIkU9a.png?1)

Source level configuration options (`Notify the Quantity Below` and `Backorders`) should be added as an additional section to the Source editing page:

![](https://i.imgur.com/2R6ZZ3a.png?1)

Stock level configuration options should be added as an additional section to the Stock editing page:

![](https://i.imgur.com/vUSDS5w.png?1)

SourceItem configuration options (`Notify the Quantity Below` and `Backorders`) should be added to the grid of SourceItems on Product Editing page 

![](https://i.imgur.com/ZwaJSaB.png?1)

StockItem configuration options which affect salability characteristics of a product are reachable via `Advanced Inventory` button on the Product Editing page

![](https://i.imgur.com/xnKDZs2.png?1)

Read more about the design of Inventory Configuration Services [here](https://github.com/magento-engcom/msi/wiki/Stock-and-Source-Configuration-design)

