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
cart_id=$(curl -X POST "$endpoint/default/V1/carts/mine" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $customer_token") && echo $cart_id && cart_id=$(echo $cart_id | tr -d '"')
```

### Add items to the cart
This article shows how to add a simple product, a configurable product, a downloadable product and a virtual product to the cart. Magento MSI has no full support for bundle product and grouped product until these issues are not resolved: [#458](https://github.com/magento-engcom/msi/issues/458), [#459](https://github.com/magento-engcom/msi/issues/459)   
There are also some known bugs with products of this type in Multi-Stock Mode when products are assigned to non-default stock.

[Add a simple product to a cart](https://github.com/magento-engcom/msi/wiki/Add-a-simple-product-to-a-cart-%5BWeb-API-Tutorial%5D)  
[Add a configurable product to a cart](https://github.com/magento-engcom/msi/wiki/Add-a-configurable-product-to-a-cart-%5BWeb-API-Tutorial%5D)  
[Add a downloadable product to a cart](https://github.com/magento-engcom/msi/wiki/Add-a-downloadable-product-to-a-cart-%5BWeb-API-Tutorial%5D)  
[Add a virtual product to a cart](https://github.com/magento-engcom/msi/wiki/Add-a-virtual-product-to-a-cart-%5BWeb-API-Tutorial%5D)  


<p align="center">
    <table width="100%">cart_id_tw=$(curl -X POST "$endpoint/test/V1/carts/mine" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $customer_token_tw") && echo $cart_id_tw && cart_id_tw=$(echo $cart_id_tw | tr -d '"')
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-13.-Get-the-customer-token-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-15.-Prepare-for-checkout-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>
