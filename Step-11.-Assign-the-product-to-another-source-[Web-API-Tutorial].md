Replace the value of `sku` property to adapt this to your needs.

**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/source-items`  

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
  "sourceItems": [
    {
      "sku": "Simple Running Backpack",
      "source_code": "txspeqs",
      "quantity": 250,
      "status": 1
    }
  ]
}
```

**Response**  
Magento returns an empty array.  
`[]`

**Complete cURL request sample**
```
source_code_1="default" && curl -X POST "$endpoint/all/V1/inventory/source-items" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"sourceItems":[{"sku":"'"$simple_product_SKU"'","source_code":"'"$source_code_2"'","quantity":250,"status":1}]}'
```

<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-10.-Unassign-the-product-from-the-default-source-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-12.-Register-customer-for-the-storeview-associated-with-additional-website-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>