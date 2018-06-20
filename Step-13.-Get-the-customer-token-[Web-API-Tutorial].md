To get a  customer token, you must specify the user’s username and password in the payload.

**Endpoint**  
`POST http://<host>/rest/default/V1/integration/customer/token`  

**Headers**  
`Content-Type application/json`  

**Payload**  
``` 
{
    "username": "jdoe@example.com",
    "password": "Password1"
}
```
  
**Response**  
Magento returns the customer's access token.  
`8mu1d2tm0pqojd2vp7fy0mpa3uqv5p2q`

**Complete cURL request sample**
```
customer_token=$(curl -X POST "$endpoint/$store_view_code/V1/integration/customer/token" \
 -H "Content-Type: application/json" \
 -d '{"username":"jdoe@example.com","password":"Password1"}') && echo $customer_token $ && customer_token=$(echo $customer_token | tr -d '"')
```

<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-12.-Register-customer-for-the-storeview-associated-with-additional-website-%5BWeb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-14.-Create-a-cart-and-add-products-to-it-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>