
## Install and Upgrade MSI

**Release Status:** GA with Magento v2.3.0 on November 28,2018

**Install Method**: Composer MetaPackage - MSI is installed as a Core Bundled Extension of Magento Open Source and Commerce. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) **Important:** To correctly receive the dependency and install, you must install via [Composer with a Meta Package](https://devdocs.magento.com/guides/v2.3/install-gde/composer.html). 

The MSI extension installs as a Core Bundled Extension (CBE) in 2.3.x Magento Open Source and Commerce. Additional steps will not be required for installing and enabling the new Inventory Management features in that package.

MSI installs via this line as a CBE:

```
magento/inventory-composer-metapackage = ^1.0.2
```

For a fresh install, see the [Magento DevDocs Installation Guide](https://devdocs.magento.com/guides/v2.3/install-gde/bk-install-guide.html).

When installed or upgraded, MSI adds the following modules enabled by default:

```
        'Magento_Inventory' => 1,
        'Magento_InventoryAdminUi' => 1,
        'Magento_InventoryApi' => 1,
        'Magento_InventoryBundleProduct' => 1,
        'Magento_InventoryBundleProductAdminUi' => 1,
        'Magento_InventoryCatalog' => 1,
        'Magento_InventorySales' => 1,
        'Magento_InventoryCatalogAdminUi' => 1,
        'Magento_InventoryCatalogApi' => 1,
        'Magento_InventoryCatalogSearch' => 1,
        'Magento_InventoryConfigurableProduct' => 1,
        'Magento_InventoryConfigurableProductAdminUi' => 1,
        'Magento_InventoryConfigurableProductIndexer' => 1,
        'Magento_InventoryConfiguration' => 1,
        'Magento_InventoryConfigurationApi' => 1,
        'Magento_InventoryGroupedProduct' => 1,
        'Magento_InventoryGroupedProductAdminUi' => 1,
        'Magento_InventoryGroupedProductIndexer' => 1,
        'Magento_InventoryImportExport' => 1,
        'Magento_InventoryIndexer' => 1,
        'Magento_InventoryLowQuantityNotification' => 1,
        'Magento_InventoryLowQuantityNotificationAdminUi' => 1,
        'Magento_InventoryLowQuantityNotificationApi' => 1,
        'Magento_InventoryMultiDimensionalIndexerApi' => 1,
        'Magento_InventoryProductAlert' => 1,
        'Magento_InventoryReservations' => 1,
        'Magento_InventoryReservationsApi' => 1,
        'Magento_InventoryCache' => 1,
        'Magento_InventorySalesAdminUi' => 1,
        'Magento_InventorySalesApi' => 1,
        'Magento_InventorySalesFrontendUi' => 1,
        'Magento_InventoryShipping' => 1,
        'Magento_InventorySourceDeductionApi' => 1,
        'Magento_InventorySourceSelection' => 1,
        'Magento_InventorySourceSelectionApi' => 1,
        'Magento_InventoryShippingAdminUi' => 1,
```

The previous modules `CatalogInventory` for Open Source and `ScalableInventory` for Commerce were deprecated (and will be removed in 2.4). 

To manage Inventory Management/MSI settings, see the [Admin User Guide](https://docs.magento.com/m2/ce/user_guide/catalog/inventory-configure-inventory-management.html) or [Global Settings](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings) in this wiki. If you disable Manage Stock, this affects calculations not the modules.

### Disabling MSI

If you need to fully remove or disable the MSI extension, you will need to disable the listed modules above (change 1 to 0 in `composer.json`). You should only need to disable the extensions in the following situations: 

* To speed up upgrade of merchants currently on Magento 2.0/2.1/2.2 and migrating to 2.3.0.
* To support inventory customization. For example, if you have a custom implementation of Multi-Sourcing or Magento Order Management merchants. 
* To use Magento Order Management (MOM or OMS). The current MOM connector does not support MSI interfaces. For MOM merchants to upgrade to Magento 2.3.0, they need to disable MSI modules. 

<!-- ### Beta MSI Install

All MSI and Inventory Management features are included when installing or upgrading to Magento Open Source and Commerce Beta as of 2.3.0-Beta32 (final beta). By default, MSI is installed and enabled when installing or upgrading to the Magento beta package. No additional installation is required.

To install, add the following line to your `composer.json`:

```
"require": {
        "magento/product-community-edition": "2.3.0-beta32",
    },
```

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) As packages release, you may need to update this version.-->

### Upgrading to MSI

<!-- #### Upgrading to Magento Commerce 2.3.0-beta
Prior to upgrading to beta, you must disable the `ScalableInventory` module in `composer.json`. MSI replaces this module.

When upgrading an existing Magento installation, MSI modules will be disabled by default. To enable the MSI modules, use the `magento module:enable` command. For more information please reference to [Magento Developers Documentation](https://devdocs.magento.com/guides/v2.2/install-gde/install/cli/install-cli-subcommands-enable.html).-->
Upgrading to Magento 2.3.0 automatically installs and upgrades with MSI when installing via Composer Meta Package. Follow DevDocs [Software Upgrade Guide](https://devdocs.magento.com/guides/v2.3/comp-mgr/bk-compman-upgrade-guide.html) for more information. All required and deprecated modules also automatically update accordingly. You do not need to make additional changes or updates. 

For a list of deprecated modules, see DevDocs [CatalogInventory](https://devdocs.magento.com/guides/v2.3/inventory/catalog-inventory-replacements.html) and [ScalableInventory](https://devdocs.magento.com/guides/v2.3/inventory/scalable-inventory-replacements.html) for Commerce.

With MSI installed, you should have Manage Stock enabled and all MSI features available. To verify and review configurations, see [Configuring Inventory Management](https://docs.magento.com/m2/ee/user_guide/catalog/inventory-configure-inventory-management.html) or [MSI Global Settings(wiki)](https://github.com/magento-engcom/msi/wiki/MSI-Global-Settings#managing-inventory-in-magento).

## MSI Release Notes

### MSI 1.0.2 / Magento 2.3.0

**Magento Release:** GA with Magento v2.3.0 Open Source and Commerce on November 28,2018
**Module version:** `inventory-composer-metapackage = 1.0.2`

* Add Default Source and Default Stock when installed and enabled to all products.
* Add Single and Multi Source modes for merchants to create custom sources for warehouses, brick-and-mortar stores, dropshipping, and distribution centers. 
* Support single sourcing and multi-sourcing of products
    
    Note: Multi-sourcing supported for all products except bundle.
* Create custom stock to aggregate a virtual inventory from assigned sources and sales channels (websites and extended options) 
* Use Source Selection Algorithm for priority (out-of-the-bow) to review shipping recommendations 
* Ship partial and distributed shipments from multiple sources 
* Support orders for multiaddress shipping
* Track, update, and transfer inventory quantities per source
* Use bulk product action options for assigning sources, unassigning sources, and transferring stock from one source to another
* Manage stock quantities from shopping cart to order to shipment
* Return stock automatically for canceled orders and issues credit memos
* Receive notifications for low available/salable inventory, out-of-stock, and backorders
* Extend algorithms for customized source and order matching per sales channel
* Integrate with 3rd party inventory systems, warehouses, and order management using MSI APIs
* B2B support with MSI

    Note: For B2B to work, those products must currently be associated to the Default Stock. Updates are in progress for a later release to resolve this issue and support custom stocks. 

For known issues, see [2.3.0 Release Notes](https://devdocs.magento.com/guides/v2.3/release-notes/ReleaseNotes2.3.0OpenSource.html#known-issues).

### MSI Next Release 

**Important:** The following information is in-progress for a new MSI package release.

**Magento Release:** 2.3.0 Open Source and Commerce
**Module version:** `inventory-composer-metapackage = TBD` <!-- 1.0.3>

* Add support for ElasticSearch for Single and Multi Sources modes. You can now configure and use ElasticSearch with custom Multi Source implementations. This fixes a known issue for 2.3.0. <!-- PR https://github.com/magento-engcom/msi/pull/1943 >
* Enable **Runs asynchronously** by default. This is a global store setting. <!-- PR https://github.com/magento-engcom/msi/pull/1956 >
* Add a new Source Selection Algorithm for Distance-Based recommendations. <!-- PR https://github.com/magento-engcom/msi/pull/1866 >