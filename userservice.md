# User Service

- GET `/api/user/id/:id`
  - Request:
  - Response:
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "info": {
    "creationTime": "<unixnanotime>"
  }
}
```

- GET `/api/user/id/:id/private`
  - Request:
    - `Authorization: Bearer <jwt_token>`
  - Response:
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "info": {
    "creationTime": "<unixnanotime>"
  }
}
```
