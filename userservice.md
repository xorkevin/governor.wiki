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
    - `Authorization: Bearer cn389ncoiwuencr`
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
