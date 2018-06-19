**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/stocks`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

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

[<< back ](https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D) | [content](https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D) | [next >>](https://github.com/magento-engcom/msi/wiki/Step-1.-Get-the-admin-token-%5BWeb-API-Tutorial%5D)