For information about each stage of the order workflow, including how to process orders, create invoices, and make shipments, see the standard documentation (Sales > [Order Management](http://docs.magento.com/m2/ce/user_guide/sales/order-management.html) in the Magento User Guide). That section of the User Guide also describes how to issue credit memos and manage returns.

When implementing MSI with order handling, though, there are special configurations to consider. These include the following:

* How the Source Selection Algorithm (SSA) is applied at checkout
* How you can re-run the SSA as needed for orders that have not been shipped or have been partially shipped
* How you can override choices of the SSA when creating shipments, but not affect the amount charged to the customer
* How you can refund orders (via a credit memo), either in full or in part. The system can return a product to stock when that is selected on the credit memo.
* How to handle stock operations for orders that are cancelled before they are fulfilled

# How the SSA Is Applied at Checkout
As described in the Global Settings section of this chapter, the SSA enables you to specify which sources supply stock to a specific web site.

MSI handles all orders the same way, whether the orders are placed from the frontend or from the admin panel. For any type of checkout, you set the priority of the sources in the Assign Sources grid on the New Stock page.

Here is the Assign Sources grid with only the default source:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-b4.png)

Here is the Assign Sources grid after assigning other sources:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-assign-sources-after.png)

The priority of the sources is set by their top-to-bottom order.  The higher the source in the list, the higher its priority of use.

## Apply the Source Selection Algorithm During Checkout on the Frontend
End users do not see anything related to MSI. It only affects orders created from the admin panel.

## Apply the Source Selection Algorithm During Checkout

The Source Selection Algorithm page in the Shipping path has more configurability.  To get to it, follow these steps:

1. Create stock and assign at least a couple of sources to it.
1. Create a product and assign it to the same sources.
1. Place an order for this product, and fulfill it with non-default stock.  To place the order:
    1. Tap Sales in the Admin menu.
    1. Choose Orders.
    1. Tap the Create new Order button.
    1. Choose existing customer or create a new one.
    1. Tap the Add Products button.
    1. Choose the product from the list.
    1. Tap the Submit Order button.
    1. Fill in required fields.
    1. Click Ship on the upper menu bar.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-get-to-ssa.png)
:--:
*Getting to the Source Selection Shipment Page*

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-ssa-ship.png)
:--:
*Source Selection Shipment Page*

(Note that an order must be invoiced before it is shipped.)

The Source Selection Shipment page enables you to choose a specific source for a product shipment.  You make the choice in the Source menu.

You can also choose the quantity of stock to deduct from the source you choose in the Qty To Deduct column.

<!--After choosing the source and assigning a quantity of stock, you can tap the Source Selection Algorithm button to have the algorithm deduct the product from the stock. -->

Tap Proceed to Shipment to start the shipping process.

# Re-run Source Selection Algorithm
If you need to, you can re-run the source selection algorithm for orders that have not been shipped or have been partially shipped.

The algorithm when re-run may produce a different result if priority had been changed since the last time the SSA was run, or if product quantities have changed due to other orders or inventory adjustments. It will not produce a different result if you manually adjust the quantities on this page.

# Override Choices of Algorithm
When creating shipments, you can override the choices of the algorithm without affecting the amount charged to the customer.  To do so, adjust the quantities to ship from each source.

# Refund Orders
You can refund orders (via a credit memo), either in full or in part. This is described in the Magento User Guide (Sales > Order Management > Credit Memos > Issuing a Credit Memo).

The MSI functionality enables you to return a product to the correct stock by using a credit memo. Click the Return to Stock checkbox to do so.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/images/msi-refund-stock.png)

The product returns to the specific source it came from.  You can check by looking at the product's page.

## Handle Stock Operations for Orders That Are Cancelled before They Are Fulfilled
If an order has not been shipped and it is cancelled, then a compensation reservation is automatically entered for it.  There has been no final stock deduction on the order because it was not shipped.

## Concurrent Checkout Feature

The Concurrent Checkout feature tracks and reserves sales, preventing sales from overselling stock, but only when each source is assigned to one stock.

If you assign each source to only one stock (in other words, no sources are assigned to more than one stock), then you will never run into the situation where you could potentially oversell inventory when multiple users are checking out at the same time.

However, if you assign one or more sources to more than one stock, then you could potentially have the problem, but it would be very rare. You would have to have two customers trying to order the last remaining inventory of the same products.

This feature is transparent to the end customer.  It keeps track of the stock (product) that comes from different sources (warehouses) and keeps everything in order, including where the stock came from. It uses a reservation system when the customer places an order, but again, that is behind the scenes.  The admin will not ever get stuck selling too many products because several customers buy the same final product at the exact same time, unless the admin has assigned one or more sources to more than one stock.
