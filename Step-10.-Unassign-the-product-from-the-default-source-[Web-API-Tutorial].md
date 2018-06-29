At the moment of writing this tutorial any product that is created is automatically assigned to the Default Source. It is normal and expected behaviour but this is not what we want.

**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/source-items-delete`  

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
	"sourceItems": [{
		"sku": "Simple Running Backpack",
		"source_code": "default"
	}]
}
```

**Response**  
Magento returns an empty array.  
`[]`

**Complete cURL request sample**
```
source_code_1="default" && curl -X POST "$endpoint/all/V1/inventory/source-items-delete" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"sourceItems":[{"sku":"'"$simple_product_SKU"'","source_code":"'"$source_code_1"'"}]}'
```

<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-9.-Create-a-product-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-11.-Assign-the-product-to-another-source-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>
