Sources represent locations holding available product stock. Any place with available stock and capable of order fulfillment can be added as a source. These locations can include warehouses, brick-and-mortar stores, distribution centers, and drop shippers. MSI manages your inventory and allocates specific sources to fulfill orders based on algorithms and configurations. For example, orders fulfill against warehouses stock before stores.

Add and manage sources through the **Manage Sources** page, available through the **Stores** menu. All stores begin with a Default Source. You can edit this source for a default location for all or a majority of your stock. A Single Source merchant should use the Default Source, updating the settings as needed. If you create additional sources, you become a Multi Source Merchant. 

We recommend creating new sources for each location fulfilling shipped orders. After creating sources, you can start [assigning product stock](https://github.com/magento-engcom/msi/wiki/Create-Stock).

## Adding a New Inventory Source

1. On the Admin sidebar, tap **Stores**. Then under Settings, choose **Manage Sources**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-manage-sources.png)
:----:
*Manage Sources*

2. In the upper-right corner, tap **Add New Source**.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-source1.png)
:--:
*New Source*

3. Enter **General** information for the source:

    * (Required) Enter a unique **Name** to identify the inventory source.

    * (Required) Enter a unique **Code** in lowercase characters. If necessary, you can use a hyphen instead of a space. The code is used when allocating stock to a source.

    * Select **Enable** if this source will fulfill orders as soon as products are assigned. The source must have  assigned stock for one or more websites.

    * Enter a brief **Description** of this inventory source for reference. This can be helpful if you have multiple warehouses or stores in a city or country.

    * Enter the **Latitude** and **Longitude** for the Global Positioning System (GPS) coordinates of the facility location. You can use [Google Maps](https://support.google.com/maps/answer/18539?co=GENIE.Platform%3DDesktop&hl=en) to find the GPS coordinates. In Google Maps, enter the address in the Search box. Right-click the marker on the map and choose **What’s here?** The GPS coordinates appear in the details box below the street address.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-source-general.png)
:--:
*General*

4. Enter **Contact Info** for a primary contact at the location:

    * Enter the **Contact Name** of the primary contact.

    * Enter the **Email** address of the primary contact.

    * In the **Phone** field, enter the area code and phone number of the primary contact.

    * In the **Fax** field, enter the area code and phone number of the fax if available.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-source-contactinfo.png)
:--:
*Contact Info*

5. Enter the physical Address Data for the location:

    * (Required) Choose the **Country** where the inventory source is located.

    * In the **State/Province** field, enter the two-letter abbreviation for the state or province where the inventory source is located.

    * Enter the **City**.

    * Enter the physical **Street** address.

    * In the **Postcode** field, enter the ZIP or postal code.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-source-address.png)
:--:
*Address Data*
<!--
6. Expand the Carriers section. Then, set use global Shipping configuration to one of the following:

Yes: Uses the point of origin described in Shipping Settings (Stores > Settings > Configuration >  Sales > Shipping Settings) for the global configuration.

No: Uses the shipping method you choose from the list. To choose several, hold down the Ctrl key, and click each method.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-new-source-carriers.png)
:--:
*Carriers*
-->
6. Save your work:
    *  To save your work and continue editing, tap **Save & Continue**.
    *  To save your work and return to the Manage Sources page, click the down arrow and choose **Save & Close**.
    *  To save your work on the current source record and enter a new source, choose **Save & New**.
