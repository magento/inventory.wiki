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

Taking into account that determining a value of particular option the system should make a series of fallbacks (upper level by scope SourceItem -> Source -> Global) until it retrieves the specified value, for example, 
we need to determine `backorders` configuration option for particular SourceItem by `SKU` and `Source Code`, if the value is set - the system returns this value, if the value is absent in the storage, the system should proceed with fallback to Source level and then to Global one.

Read more about the design of Inventory Configuration Services [here](https://github.com/magento-engcom/msi/wiki/Stock-and-Source-Configuration-design)

We need to organize a storage of configuration options which would be effective for these kinds of fallbacks.

# Proposed DB structure

### InventoryConfiguration Table

`sku` (nullable = true) | `source_code` (nullable = true)  | `stock_id` (nullable = true)  | `config_option` | `value` (string)

Such structure helps to store both Source and Stock configuration on all levels into the same table.
For example, to retrieve Source Item configuration options next SQL query should be executed:

```
select * from inventory_configuration where sku = %sku% and source_code = %source_code% and stock_id is NULL
```

To retrieve Source level configuration options we need to execute next query:
```
select * from inventory_configuration where source_code = %source_code% and sku is NULL and stock_id is NULL
```

We can even implement a fallback programmatically via pure SQL using LEFT JOIN by `config_option` between two  queries above and applying `IFNULL()` to make a fallback to Source level if option is not set on SourceItem level.

 
