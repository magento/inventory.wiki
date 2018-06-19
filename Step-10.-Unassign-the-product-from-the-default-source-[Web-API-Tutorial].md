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
 -d '{"sourceItems":[{"sku":"'"$productSKU"'","source_code":"'"$source_code_1"'"}]}'
```
