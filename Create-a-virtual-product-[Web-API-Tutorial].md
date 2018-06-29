```
productSKU="Simple Running Backpack"; test_website_id="1" && curl -X POST "$endpoint/default/V1/products" -H "Content-Type: application/json" -H "Authorization: Bearer $admin_token" -d '{"product":{"sku":"20% Discount","name":"20% Discount","attribute_set_id":4,"price":100,"status":1,"visibility":4,"type_id":"virtual","weight":0.8,"extension_attributes":{"website_ids":["1"],"category_links":[{"position":0,"category_id":"4"}],"stock_item":{"qty":250,"is_in_stock":true,"is_qty_decimal":false}}}}' | json_pp
```


## Create a category  

**Endpoint**  
`POST http://<host>/rest/all/V1/categories"`

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
	"category": {
		"parent_id": 2,
		"name": "Promo Codes & Discounts",
		"is_active": true,
		"level": 2,
		"include_in_menu": true,
		"custom_attributes": [{
			"attribute_code": "is_anchor",
			"value": "1"
		}, {
			"attribute_code": "url_key",
			"value": "promo-codes-discounts"
		}, {
			"attribute_code": "url_path",
			"value": "promo-codes-discounts"
		}]
	}
}
```

**Response**  
Full information about the category that was created

**Complete cURL request sample**
```
default_category_id=2 && curl -X POST "$endpoint/all/V1/categories" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"category":{"parent_id":2,"name":"Promo Codes & Discounts","is_active":true,"level":2,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"promo-codes-discounts"},{"attribute_code":"url_path","value":"promo-codes-discounts"}]}}' | json_pp | grep -i '"id"'
```

## Create a Virtual product
After this step the virtual product with `SKU` '20% Discount' will be added to the products inventory.   
**Endpoint**  
`POST http://<host>/rest/test/V1/products`  

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
	"product": {
		"sku": "20% Discount",
		"name": "20% Discount",
		"attribute_set_id": 4,
		"price": 100,
		"status": 1,
		"visibility": 4,
		"type_id": "virtual",
		"weight": 0.8,
		"extension_attributes": {
			"website_ids": ["2"],
			"category_links": [{
				"position": 0,
				"category_id": "3"
			}],
			"stock_item": {
				"qty": 250,
				"is_in_stock": true,
				"is_qty_decimal": false
			}
		}
	}
}
```

**Response**  
Magento returns new entity.

**Complete cURL request sample**
```
discounts_category_id="3"; productSKU="Simple Running Backpack"; test_website_id="2" && curl -X POST "$endpoint/test/V1/products" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $admin_token" \
-d '{"product":{"sku":"20% Discount","name":"20% Discount","attribute_set_id":4,"price":100,"status":1,"visibility":4,"type_id":"virtual","weight":0.8,"extension_attributes":{"website_ids":["2"],"category_links":[{"position":0,"category_id":"3"}],"stock_item":{"qty":250,"is_in_stock":true,"is_qty_decimal":false}}}}' | json_pp
```


<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Create-a-simple-product-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-10.-Unassign-the-product-from-the-default-source-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>