**Endpoint**  
`GET /V1/inventory/source-selection-algorithm-list`

**Headers**  
```http
Content-Type: application/json
Authorization: Bearer <admin_token>
```

**Payload**  
None

**Complete cURL request**
```
curl -X GET "$endpoint/V1/inventory/source-selection-algorithm-list" \
-H 'Content-Type: application/json' \
-H "Authorization: Bearer $admin_token" | json_pp
```