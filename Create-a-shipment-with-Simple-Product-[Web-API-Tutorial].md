**Endpoint**  
`POST V1/inventory/source-selection-algorithm-result`

**Headers**  
```http
Content-Type: application/json
Authorization: Bearer <admin_token>
```

**Payload**  
```json
{
	"inventoryRequest": {
		"stock_id": 0,
		"items": [{
			"sku": "Simple Product MSM 1",
			"qty": 12
		}]
	},
	"algorithmCode": "priority"
}
```

**Response**  


**Complete cURL request**
```
curl -X POST "$endpoint/V1/inventory/source-selection-algorithm-result" \
-H 'Content-Type: application/json' \
-H "Authorization: Bearer $admin_token" \
-d '{"inventoryRequest":{"stock_id":0,"items":[{"sku":"Simple Product MSM 1","qty":12}]},"algorithmCode":"priority"}'
```