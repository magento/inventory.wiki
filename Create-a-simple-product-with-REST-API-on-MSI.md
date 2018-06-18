If you were redirected to this page from another tutorial then skip sections [Getting started](#getting-started) and [Complete these prerequisites](#complete-these-prerequisites) right to [Step 2. Create a category](#step-2-create-a-category)

## Getting started
Each step in this tutorial provides the following information:

**Endpoint**  
This section lists the HTTP verb and full path to the endpoint. The basic structure of a REST call in Magento is  
`<HTTP verb> http://<host>/rest/<scope>/<endpoint>`  
where:

|Element|Description|
|---|---|
|HTTP verb|One of `GET`, `POST`, `PUT`, or `DELETE`|
|host|The hostname or IP address (and optionally, port) of the Magento installation.|
|scope|Specifies which store the call affects. In this tutorial, this value is `default`.|
|endpoint|The full URI (Uniform Resource Identifier) to the endpoint. These values always start with `/V1`. For example, `/V1/orders/4`.|

**HTTP headers**  
This section indicates which key/value pairs you must specify in the HTTP headers. All calls require one or more HTTP headers.

**Payload**  
This section lists the information that is sent to Magento. All payload samples are valid and can be copied and pasted into your calls, but you might need to change the id values that Magento returns.

**Response**  
This section lists the information that Magento sends to the REST client. These values are often referenced in other steps in the tutorial. The values Magento returns might be different than the values listed in the examples provided in this tutorial.

**Complete cURL request sample**
This section contains the code that can be copied and pasted to UNIX-like console emulator (Bourne Shell for example) with cURL support. The information that should be modified by the user will be enclosed between angle brackets. Example:
```
endpoint="http://<host>/rest"
curl -X GET "$endpoint/V1/directory/countries" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" | json_pp | grep -in -B3 -A3 "United States"
```
where:  
* `endpoint` is a temporary variable set to Bourne Shell environment. You have access to it only during this terminal session. It is not reachable in other tab or window or if the terminal is reopened.  
* `<host>` is the Magento Base URL   
* `json_pp` is the prettifier (only humans need it)  
* `grep` is used for search and highlighting information

## Complete these prerequisites
* Install a Magento 2.3.0 MSI (or later) instance.
* Install a REST client. You can use any REST client to send calls to Magento. [Postman](https://www.getpostman.com/) is recommended.
* Know how to construct a REST call in Magento. See [Construct a request](https://devdocs.magento.com/guides/v2.3/get-started/gs-web-api-request.html) for details.
* [Generate a local API reference](https://devdocs.magento.com/guides/v2.3/rest/generate-local.html).
* Find the [Magento MSI WebAPI wiki on Github](https://github.com/magento-engcom/msi/wiki/Source-WebAPI).

## Step 1. Get the admin token
Most REST calls to Magento require an authorization token. The token allows Magento to verify that the caller is authorized to access a system resource. To get a token, you must specify the user’s username and password in the payload.

By default, an admin token is valid for 4 hours. To change this value, log in to Admin and go to **Configuration > Services > OAuth > Access Token Expiration**.

See [Token-based authentication](https://devdocs.magento.com/guides/v2.3/get-started/authentication/gs-authentication-token.html) for more information about authorization tokens.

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

## Step 2. Create a category Sport Equipment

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
		"name": "Sport Equipment",
		"is_active": true,
		"level": 2,
		"include_in_menu": true,
		"custom_attributes": [{
			"attribute_code": "is_anchor",
			"value":Backpacks "1"
		}, {
			"attribute_code": "url_key",
			"value": "sport-equipment"
		}, {
			"attribute_code": "url_path",
			"value": "sport-equipment"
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
 -d '{"category":{"parent_id":"'"$default_category_id"'","name":"Sport Equipment","is_active":true,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"sport-equipment"},{"attribute_code":"url_path","value":"sport-equipment"}]}}' | json_pp
```

## Step 3. Create a category Backpacks

**Endpoint**  
`POST http://<host>/rest/all/V1/categories"`

**HTTP headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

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
sports_equipment_category_id=3 && curl -X POST "$endpoint/all/V1/categories" \
 -H "Content-Type: application/json" \
 -H "Authorization: Bearer $admin_token" \
 -d '{"category":{"parent_id":"'"$sports_equipment_category_id"'","name":"Backpacks","is_active":true,"include_in_menu":true,"custom_attributes":[{"attribute_code":"is_anchor","value":"1"},{"attribute_code":"url_key","value":"backpacks"},{"attribute_code":"url_path","value":"backpacks"}]}}' | json_pp
```

## Step 4. Create the product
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
		"price": 10,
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
-d '{"product":{"sku":"'"$productSKU"'","name":"'"$productSKU"'","attribute_set_id":4,"price":10,"status":1,"visibility":4,"type_id":"simple","weight":0.8,"extension_attributes":{"website_ids":["'"$test_website_id"'"],"category_links":[{"position":0,"category_id":"'"$backpacks_category_id"'"}],"stock_item":{"qty":250,"is_in_stock":true,"is_qty_decimal":false}}}}' | json_pp
```
