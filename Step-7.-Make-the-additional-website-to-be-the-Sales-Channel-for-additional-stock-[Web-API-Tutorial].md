**Endpoint**  
`PUT http://<host>/rest/all/V1/inventory/stocks/2`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
  "stock": {
    "stock_id": 2,
    "name": "Stock 2",
    "extension_attributes": {
      "sales_channels": [
        {
          "type": "website",
          "code": "test"
        }
      ]
    }
  }
}
```
**Response**  
 
**Complete cURL request**
```
curl -X PUT "$endpoint/all/V1/inventory/stocks/$stock_id_2" \
 -H 'Content-Type: application/json' \
 -H "Authorization: Bearer $admin_token" \
 -d '{"stock":{"stock_id":"'"$stock_id_2"'","name":"'"$stock_name_2"'","extension_attributes":{"sales_channels":[{"type":"website","code":"additional"}]}}}'
```

<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-6.-Create-another-Website-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-8.-Configure-shipping-and-payment-methods-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>
