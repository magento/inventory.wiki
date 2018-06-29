The `stock.name` attribute is required.

**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/stocks`

**Headers**  
```http
Content-Type: application/json
Authorization: Bearer <admin_token>
```

**Payload**  
```
{
   "stock" : {
      "name" : "Stock 2"
   }
}
```
**Response**  
Magento returns the `stock_id`, which is an integer:
`2`

 
**Complete cURL request**
```
stock_name_2="Stock 2" && stock_id_2=$(curl -X POST "$endpoint/all/V1/inventory/stocks" \
 -H 'Content-Type: application/json' \
 -H "Authorization: Bearer $admin_token" \
 -d '{"stock":{"name":"'"$stock_name_2"'"}}') && echo $stock_id_2
```

<p align="center">
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-2.-Create-additional-Source-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-4.-Assign-Source-to-Stock-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>