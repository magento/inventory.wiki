One of the most significant parts of MSI is Source Selection Algorithm(**SSA**). At moment of writing, there is only one available SSA in MSI. You can get the list of all available algorithms this way:
 
**Endpoint**  
`GET V1/inventory/source-selection-algorithm-list`

**Headers**  
```http
Content-Type: application/json
Authorization: Bearer <admin_token>
```

**Payload**  
None

**Response**  
```
[                                                                                                                                                                                                      
   {                                                                                                                                                                                                   
      "title" : "Source Priority",                                                                                                                                                                     
      "code" : "priority",                                                                                                                                                                             
      "description" : "Algorithm which provides Source Selections based on predefined priority of Source"                                                                                              
   }                                                                                                                                                                                                   
]
```

**Complete cURL request**
```
curl -X GET "$endpoint/V1/inventory/source-selection-algorithm-list" \
-H 'Content-Type: application/json' \
-H "Authorization: Bearer $admin_token" | json_pp
```

The goal of any SSA is to provide the best source item selection computed by the algorithm. We get the list of SKU and QTY per Stock as a result.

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

[Create a shipment with Simple Product](https://github.com/magento-engcom/msi/wiki/Create-a-shipment-with-Simple-Product-%5BWeb-API-Tutorial%5D)  
[Create a shipment with Configurable Product](https://github.com/magento-engcom/msi/wiki/Create-a-shipment-with-Configurable-Product-%5BWeb-API-Tutorial%5D)  
[Create a shipment with Downloadable Product](https://github.com/magento-engcom/msi/wiki/Create-a-shipment-with-Downloadable-Product-%5BWeb-API-Tutorial%5D)  
[Create a shipment with Virtual Product](https://github.com/magento-engcom/msi/wiki/Create-a-shipment-with-Virtual-Product-%5BWeb-API-Tutorial%5D)  

<p align="center">
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-17.-Create-an-invoice-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-19.-Issue-a-partial-refund-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>

