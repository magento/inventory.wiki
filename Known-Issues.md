# Known issues related to Order Lifecycle

| Status | Release | Issue Description | JIRA Link | Affected MSI component | PRs | 
| :-------------: | :-------------: | :------------- | ---------| ---------| ---------| 
| ✅Fixed | 2.3.0 | Order with simple product after partial cancellation and credit memo has status 'Processing' | [MAGETWO-96262](https://jira.corp.magento.com/browse/MAGETWO-96262) | | |
| Open | 2.3.1 | Wrong calculation for shipment in order with bundle product after partial invoice and cancellation | [MAGETWO-96346](https://jira.corp.magento.com/browse/MAGETWO-96346) | | |
| Open | 2.3.1 | Order status is processing after full invoice partial shipment and refund | [MAGETWO-96456](https://jira.corp.magento.com/browse/MAGETWO-96456) | | |
| Open | 2.3.1 | Wrong calculation of invoiced items in shipment document in order with bundle product after partial invoice | [MAGETWO-96545](https://jira.corp.magento.com/browse/MAGETWO-96545) | | |
| Open | 2.3.1 | Configurable product with 2 options (red and blue). I placed 10 for the red option then invoiced 3 qtys in the back-end. However, the "qty_invoiced" is different between the parent item and the child item in the "sales_order_item" table. I think the QtyInvoiced should be 3 instead of 10 for Red options. | [MAGETWO-96578](https://jira.corp.magento.com/browse/MAGETWO-96578) | [1905](https://github.com/magento-engcom/msi/issues/1905) | |
| Open | - | Wrong order status for order with bundle product after partial shipping and partial refund | [MAGETWO-98526](https://jira.corp.magento.com/browse/MAGETWO-98526) | | |

