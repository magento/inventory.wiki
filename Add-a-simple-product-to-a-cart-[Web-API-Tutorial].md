To add a simple product to a cart, you must provide `SKU`, the `quantity`, and the `quote ID`, which was generated when the cart was created.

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
curl -X POST "$endpoint/test/V1/carts/mine/items" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $customer_token_tw" \
-d '{"cartItem":{"sku":"'"$simple_product_SKU"'","qty":1,"quote_id":"'"$cart_id"'"}}' | json_pp
```

<p align="center">
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-14.-Create-a-cart-and-add-products-to-it-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-15.-Prepare-for-checkout-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>