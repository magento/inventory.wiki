## Table of Contents
* [Configure In-Store Pickup delivery](#configure-in-store-pickup-delivery)
* [Create a Pickup Location](#create-a-pickup-location)
* [Search Pickup Locations](#search-pickup-locations)
* [Search Pickup Locations using GraphQL](#search-pickup-locations-using-graphql)
* [Place order using In-Store Pickup delivery method](#place-order-using-in-store-pickup-delivery-method)
* [Place order using In-Store Pickup delivery method with GraphQL](#place-order-using-in-store-pickup-delivery-method-with-graphql)

## In-Store Pickup API Tutorials

### Configure In-Store Pickup delivery

Go to `Stores > Configuration > Sales > Delivery Methods` and enable In-Store Delivery.

|Delivery type|Configuration name|Enabled by default?|
|---|:---:|---:|
|In-Store Delivery|in_store|No|

Next, configure [Distance Priority](https://docs.magento.com/m2/ce/user_guide/catalog/inventory-configure-distance-priority.html) algorithm provider - it is used for searching pickup locations by radius.

### Create a Pickup Location

The `name`, `source_code`, `country_id`, and `postcode` attributes are required for a Source creation.

`city`, `street` and `phone` are required for Pickup Location additionally.

**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/sources`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
  "source": {
    "description": " Source #17",
    "source_code": "txspeqs",
    "phone": "(555) 555-5555",
    "email": "sales@company.com",
    "postcode": "77010",
    "longitude": -95.383056,
    "enabled": true,
    "contact_name": "Ethan Carter",
    "latitude": 29.762778,
    "region_id": 57,
    "region": "Texas",
    "name": "Texas Sport Equipment Source #017",
    "country_id": "US",
    "city": "Houston",
    "street": "4631 Airport Blvd #125",
    "extension_attributes": {
      "is_pickup_location_active": true,
      "frontend_name": "Sport Equipment Store",
      "frontend_description": "Sport Equipment Store description"
    }
  }
}
```
**Response**  
Magento returns an empty array.  
`[]`

## Search Pickup Locations
**TODO**

## Search Pickup Locations using GraphQL
**TODO**

## Place order using In-Store Pickup delivery method

First of all, proceed with steps 1-6 described in the [Order Processing with REST API on MSI tutorial](https://github.com/magento/inventory/wiki/Order-Processing-with-REST-API-on-MSI). 

**TODO**

## Place order using In-Store Pickup delivery method with GraphQL
**TODO**

## Mark Order as Ready for Pickup
Send an email to the customer that order is ready to be picked up, and create a shipment.

**Endpoint**  
`POST http://<host>/rest/all/V1/order/notify-orders-are-ready-for-pickup`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
  "orderIds": [
    81
  ]
}
```

**Response**  

Magento returns an array with success status and array of error messages for each failed order.   
```
{
  "successful": true,
  "failed": []
}
```
