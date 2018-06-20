## Create an attribute set for configurations
Lets keep the Default attribute set from changing and create one new attribute set where we can add anything we will need.

**Endpoint**  
`POST http://<host>/rest/all/V1/products/attribute-sets`

**HTTP headers**  
```http
Content-Type: application/json 
Authorization: Bearer <admin_token>
```

**Payload**  
```json
{
  "attributeSet": {
    "attribute_set_name": "Configurable Hoodies and Sweatshirts",
    "entity_type_id": 4
  },
  "skeletonId": 4
}
```
**Response**  
Full information about the attribute set that was created with assigned `attribute_set_id` equal to `9`

**Complete cURL request sample**
```shell
curl -X POST "$endpoint/all/V1/products/attribute-sets" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"attributeSet":{"attribute_set_name":"Configurable Hoodies and Sweatshirts","entity_type_id":4},"skeletonId":4}' | json_pp
```
## Create an attribute
**Endpoint**  
`POST http://<host>/rest/all/V1/products/attributes`

**HTTP headers**  
```http
Content-Type: application/json 
Authorization: Bearer <admin_token>
```

**Payload**
```json
{
	"attribute": {
		"attribute_code": "size",
		"entity_type_id": "4",
                "default_frontend_label": "Size",
		"frontend_labels": [{
			"store_id": 1,
			"label": "Size"
		},{
			"store_id": 2,
			"label": "Size"
		}],
		"is_required": true,
		"default_value": "",
		"frontend_input": "select",
		"is_visible_on_front": true,
		"is_searchable": true,
		"is_visible_in_advanced_search": true,
		"is_filterable": true,
		"is_filterable_in_search": true,
		"options": [{
			"label": "S",
			"value": "S",
			"sort_order": 100,
			"is_default": true,
			"store_labels": [{
				"store_id": 2,
				"label": "Size S"
			}, {
				"store_id": 1,
				"label": "Size S"
			}]
		}, {
			"label": "M",
			"value": "M",
			"sort_order": 0,
			"is_default": false,
			"store_labels": [{
				"store_id": 2,
				"label": "Size M"
			}, {
				"store_id": 1,
				"label": "Size M"
			}]
		}, {
			"label": "L",
			"value": "L",
			"sort_order": 0,
			"is_default": false,
			"store_labels": [{
				"store_id": 2,
				"label": "Size L"
			}, {
				"store_id": 1,
				"label": "Size L"
			}]
		}, {
			"label": "XL",
			"value": "XL",
			"sort_order": 0,
			"is_default": false,
			"store_labels": [{
				"store_id": 2,
				"label": "Size XL"
			}, {
				"store_id": 1,
				"label": "Size XL"
			}]
		}, {
			"label": "XXL",
			"value": "XXL",
			"sort_order": 0,
			"is_default": false,
			"store_labels": [{
				"store_id": 2,
				"label": "Size XXL"
			}, {
				"store_id": 1,
				"label": "Size XXL"
			}]
		}]
	}
}
```

**Complete cUrl request**
```
curl -X POST "$endpoint/all/V1/products/attributes" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"attribute":{"attribute_code":"size","entity_type_id":"4","default_frontend_label":"Size","frontend_labels":[{"store_id":1,"label":"Size"},{"store_id":2,"label":"Size"}],"is_required":true,"default_value":"","frontend_input":"select","is_visible_on_front":true,"is_searchable":true,"is_visible_in_advanced_search":true,"is_filterable":true,"is_filterable_in_search":true,"options":[{"label":"S","value":"S","sort_order":100,"is_default":true,"store_labels":[{"store_id":2,"label":"Size S"},{"store_id":1,"label":"Size S"}]},{"label":"M","value":"M","sort_order":0,"is_default":false,"store_labels":[{"store_id":2,"label":"Size M"},{"store_id":1,"label":"Size M"}]},{"label":"L","value":"L","sort_order":0,"is_default":false,"store_labels":[{"store_id":2,"label":"Size L"},{"store_id":1,"label":"Size L"}]},{"label":"XL","value":"XL","sort_order":0,"is_default":false,"store_labels":[{"store_id":2,"label":"Size XL"},{"store_id":1,"label":"Size XL"}]},{"label":"XXL","value":"XXL","sort_order":0,"is_default":false,"store_labels":[{"store_id":2,"label":"Size XXL"},{"store_id":1,"label":"Size XXL"}]}]}}' | json_pp
```

## Assign attribute to an attribute set
**Endpoint**  
`POST /V1/products/attribute-sets/attributes`

**HTTP headers**  
```http
Content-Type: application/json 
Authorization: Bearer <admin_token>
```

**Payload**  
```json
{
  "attributeSetId": 9,
  "attributeGroupId": 30,
  "attributeCode": "size",
  "sortOrder": 30
}
```

**Response**

**Complete cURL request**
```shell
curl -X POST "$endpoint/all/V1/products/attribute-sets/attributes" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"attributeSetId":9,"attributeGroupId":30,"attributeCode":"size","sortOrder":30}' | json_pp
```

## Step 2. Create a category
During this operation, you will get `id` of the category. You need to remember this value.
Anyway, you always can get the value of the `id` property from `catalogCategoryListV1` interface by addressing it from your [local API reference](https://devdocs.magento.com/guides/v2.3/rest/generate-local.html).  
In case you are confused with `searchCriteria` you may try to run this snippet:  
```shell
curl -X GET "$endpoint/all/V1/categories/list?searchCriteria%5BpageSize%5D=100&searchCriteria%5BcurrentPage%5D=1" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" | grep -i ',{"id"'
```

**Endpoint**  
`POST http://<host>/rest/all/V1/categories"`

**HTTP headers**  
```http
Content-Type: application/json 
Authorization: Bearer <admin_token>
```

**Payload**  
```json
{
	"category": {
		"parent_id": 2,
		"name": "Hoodies & Sweatshirts",
		"is_active": true,
		"level": 2,
		"include_in_menu": true,
		"custom_attributes": [{
			"attribute_code": "is_anchor",
			"value": "1"
		}, {
			"attribute_code": "url_key",
			"value": "hoodies-sweatshirts"
		}, {
			"attribute_code": "url_path",
			"value": "hoodies-sweatshirts"
		}]
	}
}
```

**Response**  
Full information about the category that was created and `id` that was assigned to the category

**Complete cURL request sample**
```shell
curl -X POST "$endpoint/all/V1/categories" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"category":{"parent_id":2,"name":"Hoodies & Sweatshirts","is_active":true,"level":2,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"hoodies-sweatshirts"},{"attribute_code":"url_path","value":"hoodies-sweatshirts"}]}}' | json_pp | grep -i id 
```

## Step 3. Create the product

**Endpoint**  
`POST http://<host>/rest/test/V1/products`  

**HTTP headers**  
```http
Content-Type: application/json  
Authorization: Bearer <admin_token>
```

**Payload**  
```json
{
	"product": {
		"sku": "Swim Warm-Up Hoodie",
		"name": "Swim Warm-Up Hoodie",
		"status": 1,
		"type_id": "configurable",
		"attribute_set_id": 4,
		"extension_attributes": {
			"category_links": [{
				"position": 0,
				"category_id": "3"
			}],
			"stock_item": {
				"is_in_stock": true
			}
		}
	}
}
```

**Response**
Full information about the product that was created 

**Complete cURL request sample**
```shell
configurable_product_SKU="Swim Warm-Up Hoodie"; category_id="3" && curl -X POST "$endpoint/test/V1/products" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $admin_token" \
-d '{"product":{"sku":"'"$configurable_product_SKU"'","name":"'"$configurable_product_SKU"'","status":1,"type_id":"configurable","attribute_set_id":4,"extension_attributes":{"category_links":[{"position":0,"category_id":"'"$category_id"'"}],"stock_item":{"is_in_stock":true}}}}'
```
