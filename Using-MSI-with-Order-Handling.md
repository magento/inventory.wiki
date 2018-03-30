See the existing documentation (Magento User Guide) that describes how to process orders.

When implementing MSI with order handling, though, there are special configurations to consider. These include the following:
* Applying the source selection algorithm during checkout, both on the frontend and for admin panel orders
* How merchant can re-run source selection algorithm on demand for orders that have not been shipped or have been partially shipped
* How merchant can override choices of algorithm when creating shipments, but this will not impact the amount charged to the customer
* How merchant can refund (issue credit memo) for orders, either in full or partially. Show what happens when return to stock is selected on credit memo
* describe stock operations for orders that are cancelled before they are fulfilled

# Apply the source selection algorithm during checkout, both on the frontend and for admin panel orders
## Apply the source selection algorithm during checkout on the frontend
## Apply the source selection algorithm during checkout for admin panel orders