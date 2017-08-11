## Table of Contents
* [Introduction to Web API](#introduction-to-web-api)
* [WebAPI in MSI](#webapi-in-msi)

## Introduction to Web API 

In Magento 2, the Web API testing allows us to test Magento 2 API from the client application perspective. 
Magento Web API framework provides to developers ability to utilize web services that communicate with the Magento. 
Support for both REST (Representational State Transfer) and SOAP (Simple Object Access Protocol) included on the Framework level. In Magento 2, the web API coverage is the same for both REST and SOAP.

More about Web API configuration you can find on the [Magento DevDocs](http://devdocs.magento.com/guides/v2.0/get-started/bk-get-started-api.html).

Magento has been constantly improving its Web APIs. Another big step forward on this way was integration with [Swagger](https://swagger.io/). After this integration developer can request a JSON Schema listing all the REST URLs supported by Magento instance (exactly the same as WSDL files for SOAP APIs). 

This is an example, of what you can get for out-of-the-box Magento installation: [http://devdocs.magento.com/swagger/](http://devdocs.magento.com/swagger/).
 *documentation on the Magento devdocs website is generated with SwaggerUI using a schema derived from the latest build of Magento 2 Community Edition. 
So using the built in ability to fetch the schema means you can always be sure you are getting the exact URLs supported by the site, taking into account which modules are active.

Improving Web API is very important because of concept which is called [Headless Magento](https://alankent.me/2016/12/14/headless-magento-and-extensions/) gets more and more popularity and business model  where Magento 2 integrated with other external systems (like Drupal, Wordpress etc) or custom UI (for example, Single Page Application UI written on Angular or similar JS frameworks) which interacts with Magento Back-end business logic. 

Slide from the presentation given by Riccardo Tempesta ([@RicTempesta](https://twitter.com/RicTempesta) on Twitter )
![Headless Magento 2](http://i.imgur.com/IdHfWBW.jpg)

## Web API in MSI

