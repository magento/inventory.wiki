Configurable Products work the same with MSI as they do in single source, except you can assign specific sources to child products if you need to.

Creating Configurable products is described in the Magento User Guide in Catalog > Creating Products > Configurable Product. 

The following screen capture shows a configurable product in MSI.  Note the two product sources on the right of the grid. You can see this area by tapping Catalog on the Admin bar, then Products, opening an Edit Product page, and then scrolling down the page.

![](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi-configurable-qty.png)
:--:
*Quantities in Multiple Sources for Product*

The child products have the same Assign Sources areas on their edit product pages, and Source Selection pages in shipping, as simple products do with MSI.

Acceptance Criteria:

Checkout completed with no errors when configurable products are in cart\
Quantity ordered > 1\
Associated child product is assigned to multiple sources\
Relevant sources are assigned to stock assigned to website where order is placed\
Correct stock reservation for all products in order\
Stock reservations made against sources with sufficient quantity\
Algorithm follows merchant setting (example: by priority)\
Performance of source selection algorithm > linear based on number of products and sources in cart

What to Demo:

MSI Enabled
Multiple sources created and enabled\
Configurable product with multiple simple associated products created\
Sample products associated to configurable product associated to > 1 source\
Create order from frontend containing configurable product\
Product added to cart at least twice, with different simple product selected on each line\
Quantity > 1 for each simple product selected\
Complete checkout\
Show order in admin panel\
Show correct stock reservation for products and quantities in order (in database)\