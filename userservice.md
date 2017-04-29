# User Service

- GET `/api/u/user/:id`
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

- GET `/api/u/user/:id/private`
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

- POST `/api/u/auth/login`
  - Request:
```json
{
  "username": "<username>",
  "password": "<password>"
}
```
  - Response:
```json
{
  "jwtToken": "<jwt_token>"
}
```
