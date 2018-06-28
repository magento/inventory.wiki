<!-- https://github.com/magento-engcom/msi/issues/863 for details and updates -->
**Important:** This content is for a future release. The features are not available in MSI Beta 1.0.0.

***


## Mass Action Tool

You can use the use the Mass Action tool when you want to update the inventory for multiple products. This is helpful for adding new inventory or transferring inventory between sources without editing each product individually or using import/export options.]

The actions include:

* Assign Inventory Source - Add sources to the products. This does not modify the quantity assigned to those sources.
* Unassign Inventory Source - Remove sources from the products. Any inventory quantity assigned to that source is no longer available.
* Transfer Inventory

Also, if you need to transfer a large quantity of products, mass action is the only way to complete this action in the admin panel. (It is possible to transfer a large quantity of inventory using Application Programming Interfaces (APIs), but many admin users are not familiar with APIs [see the REST API Reference]).

### Mass Assign Sources 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/mass_assign.gif)
:--:
*Mass Assign Sources*

1. On the Admin sidebar, tap Catalog. Then choose Products.

2. Select the products you want to add sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Assign Inventory Source**. Tap **OK to** verify the Mass Action tool.

4. Select the sources you want to add to the product. 

5. Tap **Assign Sources**. The sources are added to the products. 


### Mass Unassign Sources 

1. On the Admin sidebar, tap **Catalog**. Then choose **Products**.

2. Select the products you want remove from sources. Browse or search to find the products and select those checkboxes.

3. Tap the **Actions** drop-down menu, and choose **Unassign Inventory Source**. Tap **OK** to verify the Mass Action tool.

4. Select the sources you want to add to the product. 

5. Tap **Unassign Sources**. The sources are added to the products. 

<!--  ### Mass Transfer Quantities
Notes from story:

    This option is used to transfer some or all of the inventory from the selected products to a specified source. After 'Transfer Inventory' is selected, the user must be prompted for the name of the Source they want to transfer inventory quantity to using a drop-down list of available sources.
    A second option is also presented to the user: 'From Default Source Only'. This option should be a checkbox.
    If the 'From Default Source Only' option is NOT selected, all inventory quantity (aggregate across all sources for each product) for each selected product should be assigned to the specified source. It should remain assigned to any existing sources, but the quantity should be zero to reflect the inventory transfer took place.
    If the 'From Default Source Only' option is selected, all inventory quantity on the Default Source only for each selected product should be assigned to the specified source. It should remain assigned to any existing sources. The quantity on the Default Source should be zero to reflect the inventory transfer took place. -->