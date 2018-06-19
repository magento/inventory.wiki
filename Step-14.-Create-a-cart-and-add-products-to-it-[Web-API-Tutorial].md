### Create a cart
**Endpoint**  
`POST http://<host>/rest/default/V1/carts/mine`

**Headers**  
`Content-Type application/json`
`Authorization Bearer <customer token>`

**Payload**  
None

**Response**
Magento returns the `quote_id`, which is an integer: `1`

**Complete cURL request sample**
```
curl -X POST "$endpoint/default/V1/carts/mine" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $customer_token"
```

### Add items to the cart
This article shows how to add a simple product, a configurable product, a downloadable product and a virtual product to the cart. Magento MSI has no full support for bundle product and grouped product until these issues are not resolved:  
[#458](https://github.com/magento-engcom/msi/issues/458)  
[#459](https://github.com/magento-engcom/msi/issues/459)   
There are also some known bugs with products of this type in Multi-Stock Mode when products are assigned to non-default stock.
[Add a simple product to a cart]()
To add a simple product to a cart, you must provide `SKU`, the `quantity`, and the `quote ID`, which was generated when the cart was created. But first, you need to have the product in the inventory. If you already have one then copy and modify payload to fulfil the requirements otherwise we assume that you followed these instructions to [Create a simple product with REST API on MSI](https://github.com/magento-engcom/msi/wiki/Create-a-simple-product-with-REST-API-on-MSI). The following example adds a `Simple Product MSM 1` to the cart.

[Add a configurable product to a cart]()
To add a configurable product to a cart, you must provide `SKU`, the `quantity`, ..., and the `quote ID`, which was generated when the cart was created. But first, you need to have the product in the inventory. If you already have one then copy and modify payload to fulfil the requirements otherwise we assume that you followed these instructions to [Create a configurable product with REST API on MSI](https://github.com/magento-engcom/msi/wiki/Create-a-configurable-product-with-REST-API-on-MSI). The following example adds a `Configurable Product MSM 1` to the cart.

[Add a downloadable product to a cart]()
To add a downloadable product to a cart, you must provide `SKU`, ..., and the `quote ID`, which was generated when the cart was created. But first, you need to have the product in the inventory. If you already have one then copy and modify payload to fulfil the requirements otherwise we assume that you followed these instructions to [Create a downloadable product with REST API on MSI](https://github.com/magento-engcom/msi/wiki/Create-a-downloadable-product-with-REST-API-on-MSI). The following example adds a `Downloadable Product MSM 1` to the cart.

[Add a virtual product to a cart]()
To add a virtual product to a cart, you must provide `SKU`, ..., and the `quote ID`, which was generated when the cart was created. But first, you need to have the product in the inventory. If you already have one then copy and modify payload to fulfil the requirements otherwise we assume that you followed these instructions to [Create a virtual product with REST API on MSI](https://github.com/magento-engcom/msi/wiki/Create-a-virtual-product-with-REST-API-on-MSI). The following example adds a `Virtual Product MSM 1` to the cart.
