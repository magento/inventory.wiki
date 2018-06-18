If you were redirected to this page from another tutorial then skip sections [Getting started](#getting-started) and [Complete these prerequisites](#complete-these-prerequisites) right to [Step 3. Create categories](#step-3-create-categories)

## Contents  
[Getting started](#getting-started)  
[Complete these prerequisites](#complete-these-prerequisites)  
[Step 1. Get the admin token](#step-1-get-the-admin-token)  
[Step 2. Create additional Source](#step-2-create-additional-source)  
[Step 3. Create categories](#step-3-create-categories)  
[Step 4. Create a product](#step-4-create-a-product)  
[Step 5. Unassign the product from the default source](#step-5-unassign-the-product-from-the-default-source)  
[Step 6. Assign the product to another source](#step-6-assign-the-product-to-another-source)  



## Step 1. Get the admin token
Most REST calls to Magento require an authorization token. The token allows Magento to verify that the caller is authorized to access a system resource. To get a token, you must specify the user’s username and password in the payload.

By default, an admin token is valid for 4 hours. To change this value, log in to Admin and go to **Configuration > Services > OAuth > Access Token Expiration**.

See [Token-based authentication](https://devdocs.magento.com/guides/v2.3/get-started/authentication/gs-authentication-token.html) for more information abo
ut authorization tokens.

**Endpoint**  
`POST http://<host>/rest/default/V1/integration/admin/token`  

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```  
{
"username": "<admin username>",
"password": "<admin password>"
}
```
  
**Response**  
Magento returns the admin’s access token.  
`5r8cvmpr11j6gmau8990rcj2qk7unh8i`

This token must be specified in the authorization header of every call that requires admin permissions. This token is not displayed in Admin.

**Complete cURL request sample**
```
endpoint="http://<host>/rest"
username="<admin username>"
password="<admin password>"
admin_token=$(curl -X POST "$endpoint/V1/integration/admin/token" \
 -H "Content-Type: application/json" \
 -d '{"username":"'"$username"'","password":"'"$password"'"}') && echo $admin_token && admin_token=$(echo $admin_token | tr -d '"')
```
## Step 2. Create additional Source
The `name`, `source_code`, `country_id`, and `postcode` attributes are required.

**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/sources`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
   "source" : {
      "description" : " Source #17",
      "source_code" : "txspeqs",
      "phone" : "(555) 555-5555",
      "email" : "sales@company.com",
      "postcode" : "77010",
      "longitude" : -95.383056,
      "enabled" : true,
      "contact_name" : "Ethan Carter",
      "latitude" : 29.762778,
      "region_id" : 57,
      "region" : "Texas",
      "name" : "Texas Sport Equipment Source #017",
      "country_id" : "US",
      "city" : "Houston"
   }
}
```
**Response**  
Magento returns an empty array.  
`[]`

**Complete cURL request**
```
source_code_2="txspeqs" && curl -X POST "$endpoint/V1/inventory/sources" \
 -H 'Content-Type: application/json' \
 -H "Authorization: Bearer $admin_token" \
 -d '{"source":{"source_code":"'"$source_code_2"'","name":"Texas Sport Equipment Source #017","email":"sales@company.com","contact_name":"Ethan Carter","enabled":true,"description":" Source #17","latitude":29.762778,"longitude":-95.383056,"country_id":"US","region_id":57,"region":"Texas","city":"Houston","postcode":"77010","phone":"(555) 555-5555"}}'
```
You can also [Create a Source](https://github.com/magento-engcom/msi/wiki/Create-Sources) from Admin.

## Step 3. Create categories
at this point we are going to create 2 categories: ** Sports Equipment** and **Backpacks**  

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
		"name": "Sports Equipment",
		"is_active": true,
		"level": 2,
		"include_in_menu": true,
		"custom_attributes": [{
			"attribute_code": "is_anchor",
			"value":Backpacks "1"
		}, {
			"attribute_code": "url_key",
			"value": "sports-equipment"
		}, {
			"attribute_code": "url_path",
			"value": "sports-equipment"
		}]
	}
}
```
Repeat this with another payload:  
**Payload**
```
{
	"category": {
		"parent_id": 3,
		"name": "Backpacks",
		"is_active": true,
		"level": 3,
		"include_in_menu": true,
		"custom_attributes": [{
			"attribute_code": "is_anchor",
			"value": "1"
		}, {
			"attribute_code": "url_key",
			"value": "backpacks"
		}, {
			"attribute_code": "url_path",
			"value": "backpacks"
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
 -d '{"category":{"parent_id":"'"$default_category_id"'","name":"Sport Equipment","is_active":true,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"sports-equipment"},{"attribute_code":"url_path","value":"sports-equipment"}]}}' | json_pp

sports_equipment_category_id=3 && curl -X POST "$endpoint/all/V1/categories" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"category":{"parent_id":"'"$sports_equipment_category_id"'","name":"Backpacks","is_active":true,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"backpacks"},{"attribute_code":"url_path","value":"backpacks"}]}}' | json_pp
```

## Step 4. Create a product
**Endpoint**  
`POST http://<host>/rest/test/V1/products`  

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
	"product": {
		"sku": "Simple Running Backpack",
		"name": "Simple Running Backpack",
		"attribute_set_id": 4,
		"price": 70,
		"status": 1,
		"visibility": 4,
		"type_id": "simple",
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

**Complete cURL request sample**
```
backpacks_category_id="3"; productSKU="Simple Running Backpack"; test_website_id="2" && curl -X POST "$endpoint/test/V1/products" \
-H "Content-Type: application/json" \
-H "Authorization: Bearer $admin_token" \
-d '{"product":{"sku":"'"$productSKU"'","name":"'"$productSKU"'","attribute_set_id":4,"price":70,"status":1,"visibility":4,"type_id":"simple","weight":0.8,"extension_attributes":{"website_ids":["'"$test_website_id"'"],"category_links":[{"position":0,"category_id":"'"$backpacks_category_id"'"}],"stock_item":{"qty":250,"is_in_stock":true,"is_qty_decimal":false}}}}' | json_pp
```

## Step 5. Unassign the product from the default source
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

## Step 6. Assign the product to another source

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
 -d '{"sourceItems":[{"sku":"'"$productSKU"'","source_code":"'"$source_code_2"'","quantity":250,"status":1}]}'
```

![Products Catalog](https://raw.githubusercontent.com/wiki/magento-engcom/msi/msi_admin_catalog_simple_product_on_non_default_stock.png)
