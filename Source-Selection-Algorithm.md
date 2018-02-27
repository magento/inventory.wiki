When the system needs to determine from which Sources the delivery should be done - Source Selection Algorithm (SSA) has to be launched.

The main goal of SSA is to receive the total number of requested SKUs and their quantities, as well as the shipping address (the destination where the products should be shipped to), and based on particular business need which could be configured by merchant (organize delivery from Sources with Highest priority first or Minimal delivery cost etc.) algorithm should provide a list of Source Items with Quantities to deduct per each Source Item.

Based on results provided by SSA, Magento makes a deduction for each Source Item with specified quantity. A merchant can modify provided results adjusting quantities for deduction or even re-assigning sources from which delivery happen. That's why we never save results of Source Selection Algorithm as the results make sense just for given point of time, and can get invalid after some time (when stock data changed on source basis).

Minimal Viable Product (MVP) of MSI will implement Source Deduction at the time when Order has already been placed and Merchant creates Shipping for the given Order. 
That's why in current implementation we are dealing with Order object - [ShippingAlgorithmInterface](https://github.com/magento-engcom/msi/blob/4d7772f8c64160d89db27c019741538646d810f7/app/code/Magento/InventoryShipping/Model/ShippingAlgorithmInterface.php).
```php
declare(strict_types=1);
namespace Magento\InventoryShipping\Model;
use Magento\InventoryShipping\Model\ShippingAlgorithmResult\ShippingAlgorithmResultInterface;
use Magento\Sales\Api\Data\OrderInterface;
/**
 * Returns shipping algorithm result for the order (extension point, SPI)
 *
 * @api
 */
interface ShippingAlgorithmInterface
{
    /**
     * @param OrderInterface $order
     * @return ShippingAlgorithmResultInterface
     */
    public function execute(OrderInterface $order): ShippingAlgorithmResultInterface;
}
```
