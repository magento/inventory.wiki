This is the simplest example of Order Processing that takes into account all the new features that are specific for Multi-Source Inventory. This step-by-step guide is written in the form of a tutorial.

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
<p align="center">
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-3.-Create-additional-Stock-%5BWb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>