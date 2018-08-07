MSI supports order management through Magento to update inventory for invoices, shipments, refunds, and cancellations. The following information details how to use the [Source Selection Algorithm](https://github.com/magento-engcom/msi/wiki/MSI-features-and-processes#source-selection-algorithm)(SSA) for shipment recommendations and processes for managing and shipping your orders.

* [MSI supported orders](#msi-supported-orders)
* [SSA at Shipment](#ssa-at-shipment)
* [Rerun SSA and ship](#rerun-ssa-and-ship)
* [Override SSA recommendations and ship](#override-ssa-recommendations-and-ship)
* [Refund orders and update inventory](#refund-orders)
* [Cancel unshipped orders](#cancel-unshipped-orders)

For additional information on order management including processing orders, invoices, and shipments, see the [Magento User Guide](http://docs.magento.com/m2/ce/user_guide/sales/order-management.html). 

## MSI supported orders

MSI supports single orders and multiaddress orders without additional configurations, out-of-the-box. As customers or your staff enter orders, MSI tracks inventory using reservations against the salable quantity, deducting from inventory quantity when invoicing and shipping the products.

For [multiaddress orders](https://docs.magento.com/m2/ee/user_guide/shipping/shipping-multiaddress.html), a series of single orders are generated in Magento grouped according to the multiple destination addresses. During checkout, customers select each set of products associated per address during checkout generates as single orders according to the destination address. Each order includes the products associated per address. 

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-multiship.png)
:--:
*Multi Address Shipping - MultiShipping*

MSI manages inventory for these multiaddress orders exactly like single orders, allowing for SSA or overrides during shipment, partial shipments, canceling orders, and refunding with stock updates. See the following sections for details.

<!-- ## SSA at Checkout

SSA uses the priority of sources [configured per stock](https://github.com/magento-engcom/msi/wiki/Create-Stock). These priorities apply through SSA to all orders, regardless if a customer completes checkout through your website or your staff enters an order through the Magento Admin.

After adding a quantity of products to cart and completing checkout, the SSA runs using the priorities set in stocks. The algorithm works through the priority of sources, verifying the availability of Salable Quantity, option of backorders per product and source if positive quantities not available, and further configurations. 

Customers never see or interact with the SSA as it runs completely in the background, automatically updating quantity amounts and setting shipment options. The priority of the sources is set by their top-to-bottom order.  The higher the source in the list, the higher its priority of use. The following image details the source priority for a stock assigned to a UK website sales channel.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-after.png) -->

## SSA at Shipment

The Source Selection Algorithm is accessible during Shipment procedures for an order. You must have an order entered in your store to access the page. The order does not require an invoice to view available options or rerun the algorithm.

To complete and ship an order, it must have completed payment and be invoiced. At this time, you can rerun the SSA and ship, or override the SSA options and manually set the sources and quantities to fulfill shipment.

* We recommend [rerunning the SSA](#rerun-ssa-and-ship) to review recommendations. 
* If you want to change the selections, you can [override](#override-ssa-recommendations-and-ship) with manual source deductions. 
* You should use the [override](#override-ssa-recommendations-and-ship) option when shipping a partial order, completing the rest of the shipment at a later date.
<!-- To generate a test order for viewing the SSA options:

1. On the Admin sidebar, tap **Sales**. Then, choose **Orders**.
2. Tap **Create new Order**.
3. Select an existing customer or create a new one.
4. In the order, tap **Add Products**.
5. Tap the checkbox for products and enter quantities. Add products and amounts that require multiple sources.
6. Complete order information for a test order, and tap **Submit Order**. The order needs to submit. Invoices and payment are not required to review the SSA options in a test order. -->

## Rerun SSA and ship

Before proceeding to shipment, you should rerun the SSA. You can run the algorithm and complete shipping for entire orders ready for shipment or partially shipped orders. If you manually change the deductions and rerun SSA, it clears your changes and presents the latest best matches according to the algorithm.

When you rerun SSA, it checks the current quantities per source, weighing the best deductions in inventory quantities based on the selected algorithm. The initial SSA algorithm determines shipments based on source priority configured on the stock. Additional algorithms will be available in later releases, or through custom code and extensions. 

**Note:** Ensure the order has completed payment and is invoiced prior to shipping.

1. On the Admin sidebar, tap **Sales**. Then, choose **Orders**.
2. Tap the **View** link for an active order (or your test order).
3. Tap **Ship** on the upper menu bar. The ordered products, quantities, sources, and SSA options display.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-ssa-ship.png)
    :--:
    *Source Selection Shipment in an Order*

4. Tap **Source Selection Algorithm** to rerun and review recommendations. At this time, the down-arrow offers **Source Priority**, recommending shipment according to the source priority list per stock. 

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/info.png) Later releases will include additional algorithm options in the drop-arrow list.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-ssa-ship-rerun.png)
    :--:
    *Source Selection Rerun SSA*

5. The **Items Ordered** table updates with recommended amounts to deduct.

6. For the **Select a Source to Ship from**, select a Source from the drop-down menu matching the recommendation. 

7. Tap **Proceed to Shipment**. Review and complete shipment. The Inventory section displays the source, products shipping, total ordered quantity, and quantity to ship.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-order-example2.png)
    :--:
    *MSI Shipping Inventory information*

7. Tap **Submit Shipment** to complete.

If not enough products are available from one source, you will need to repeat this process to ship additional products per source. As you enter additional shipments, the information includes the current total shipped.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-order-example1.png)
:--:
*MSI Shipping Inventory information for multiple shipments*

## Override SSA recommendations and ship

You can manually override and set each source and quantity of products in an order directly through the **Ship** option. This option is helpful when you want to control every product deduction or when fulfilling partial shipments.

When selected, the **Source Selection** page displays options for selecting a source to ship from, the ordered quantity of product(s), and the currently available sources and salable quantities. Customers are not charged additional amounts when you override and modify quantities per source. 

**Note:** Ensure the order has completed payment and is invoiced prior to shipping.

1. On the Admin sidebar, tap **Sales**. Then, choose **Orders**.
2. Tap the **View** link for an active order (or your test order).
3. Tap **Ship** on the upper menu bar. The ordered products, quantities, sources, and SSA options display.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-ssa-ship.png)
    :--:
    *Source Selection Shipment in an Order*

4. For the **Select a Source to Ship from**, select a Source from the drop-down menu. The **Qty to Deduct** field is enabled to enter the amount to ship. 

    For this example, the Texas Warehouse is selected with 20 entered. To keep an on-hand quantity, this could be changed to 10 and another warehouse selected to fulfill the order.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-ssa-ship-source.png)
    :--:
    *Quantities Selected per Source*

5. Tap **Proceed to Shipment** to initiate shipping. This overrides the SSA recommendations. The inventory reservations convert to quantity deductions against the selected sources.

6. Review and complete shipment. The Inventory section displays the source, products shipping, total ordered quantity, and quantity to ship.

    ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-order-example2.png)
    :--:
    *MSI Shipping Inventory information*

7. Tap **Submit Shipment** to complete.

If not enough products are available from one source, you will need to repeat this process to ship additional products per source. As you enter additional shipments, the information includes the current total shipped.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-order-example1.png)
:--:
*MSI Shipping Inventory information for multiple shipments*

## Refund orders and update inventory

**Note:** This information is being revised/in-progress!

You can refund orders (via a credit memo), either in full or in part. For more information on refund credit memos, see the [Magento User Guide](https://docs.magento.com/m2/ee/user_guide/sales/credit-memo-create.html). 

After the order is refunded, enter another credit memo to return the product quantity to the originating source:

1. On the Admin sidebar tap **Sales**. Then, choose **Orders**.

2. Find the completed order in the grid. Then in the **Action** column, click the **View** link to open the order.

3. In the button bar at the top of the page, tap **Credit Memo**. The button appears only after an order is invoiced.

4. Complete any additions and changes needed for handling refunds in your business.

4. Tap the **Return to Stock** checkbox. The product quantity will return to the specific source. For example, if the product came from a warehouse in New York, the quantity adds back to that source. 

5. Complete the credit memo. You can verify the update in stock through the product page.

<!-- ![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-refund-stock.png)
:--:
*Credit Memo for Returning Stock* -->

## Cancel unshipped orders

If an order has not been shipped and is cancelled, MSI automatically returns the product stock to the salable quantity. Until invoice and shipping, purchased products are reserved against the salable quantity, not deducted from the actual quantity. Invoicing and shipping converts the reservation to an inventory deduction.

Behind the scenes, MSI automatically enters a compensation reservation removing the hold on the product quantity. The quantity returns to the aggregated virtual salable quantity.