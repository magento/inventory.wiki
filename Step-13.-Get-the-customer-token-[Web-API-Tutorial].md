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