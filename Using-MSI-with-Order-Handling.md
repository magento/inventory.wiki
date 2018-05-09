For information about each stage of the order workflow, including how to process orders, create invoices, and make shipments, see the standard documentation (Sales > [Order Management](http://docs.magento.com/m2/ce/user_guide/sales/order-management.html) in the Magento User Guide). That section of the User Guide also describes how to issue credit memos and manage returns.

When implementing MSI with order handling, though, there are special configurations to consider. These include the following:

* How the Source Selection Algorithm (SSA) is applied at checkout
* How you can re-run the SSA as needed for orders that have not been shipped or have been partially shipped
* How you can override choices of the SSA when creating shipments, but not affect the amount charged to the customer
* How you can refund orders (via a credit memo), either in full or in part. The system can return a product to stock when that is selected on the credit memo.
* How to handle stock operations for orders that are cancelled before they are fulfilled

# How the SSA Is Applied at Checkout
As described in the Global Settings section of this chapter, the SSA enables you to specify which sources supply stock to a specific web site. It is applied both during regular checkout of customers' products and also during unusual checkouts of products.

For any type of checkout, you set the priority of the sources in the Assign Sources grid, which you can get to from the Product Edit and New Stock pages.  

Here is the Assign Sources grid with only the default source:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-b4.png)  
 
Here is the Assign Sources grid after assigning other sources:

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-assign-sources-after.png)  

The priority of the sources is set by their top-to-bottom order.  The higher the source in the list, the higher its priority of use.
 
## Apply the Source Selection Algorithm During Checkout on the Frontend
End users do not see anything related to MSI. It only affects orders created from the admin panel.

## Apply the Source Selection Algorithm During Checkout for Admin Panel Orders

This enables you to manipulate an order's sources through the Source Selection tool.  It only works with a product in a new order.  If you have already created an order, you need to redo it.

1. Tap Sales on the Admin menu.  Then choose Orders, and the Orders page opens.

1. Choose an existing order if there is one, or tap Create New Order to open the Create New Order page.

    If you need to create a new order, on the Create New Order page, choose the customer whose order you need to place if the customer is there, or tap Create New Customer if not. 

    If you have to create a new customer, fill out the form and save it, and then return to the Create New Order page.

    On the Create New Order page, tap Add Products, and the products grid opens. 

1. Choose the products you want by clicking their checkboxes, and then tap Add Selected Product(s) to Order.

Note that you must have a stock assigned to a source, which is 

# Re-run Source Selection Algorithm
If you need to, you can re-run the source selection algorithm for orders that have not been shipped or have been partially shipped.

# Override Choices of Algorithm 
When creating shipments, you can override the choices of the algorithm without affecting the amount charged to the customer.

# Refund Orders 
You can refund orders (via a credit memo), either in full or in part. This is described in the Magento User Guide (Sales > Order Management > Credit Memos > Issuing a Credit Memo) 
The MSI functionality enables you to return a product to the correct stock by using a credit memo. Click the Return to Stock checkbox to do so.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-refund-stock.png)

The product returns to the specific source it came from.  You can check by looking at the product's stock page.

# Handle Stock Operations for Orders That Are Cancelled before They Are Fulfilled
