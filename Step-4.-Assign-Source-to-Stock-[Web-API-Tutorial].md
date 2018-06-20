To assign a source to a stock, you must specify a `source_code`, `stock_id`, and `priority`. The `priority` value indicates where the stock ranks in the list of stocks that can be used for fulfilling orders.
 
**Endpoint**  
`POST http://<host>/rest/all/V1/inventory/stock-source-links`

**Headers**  
`Content-Type application/json`  
`Authorization: Bearer <admin_token>`

**Payload**  
```
{
   "links" : [
      {
         "source_code" : "txspeqs",
         "stock_id" : "2",
         "priority" : 1
      }
   ]
}

```
**Response**  
Magento returns empty array.  
`[]`
 
**Complete cURL request**
```
curl -X POST "$endpoint/all/V1/inventory/stock-source-links" \
 -H 'Content-Type: application/json' \
 -H "Authorization: Bearer $admin_token" \
 -d '{"links":[{"stock_id": "'"$stock_id_2"'","source_code":"'"$source_code_2"'","priority":1}]}'
```
<p>
    <table width="100%">
        <tbody>
            <tr>
                <td width="1000px" align="left"><a href="https://github.com/magento-engcom/msi/wiki/Step-3.-Create-additional-Stock-%5BWb-API-Tutorial%5D">:arrow_backward: Previous Step</a></td>
                <td width="1000px" align="center"><a href="https://github.com/magento-engcom/msi/wiki/Contents-%5BWeb-API-Tutorial%5D">:book: Table of Contents</a></td>
                <td width="1000px" align="right"><a href="https://github.com/magento-engcom/msi/wiki/Step-5.-Reindex-and-flush-cache-%5BWeb-API-Tutorial%5D">Next Step :arrow_forward:</a></td>
            </tr>
        </tbody>
    </table>
</p>