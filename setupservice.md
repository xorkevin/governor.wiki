# Setup Service

#### `POST /api/setupz`
- Request
```json
{
  "admin": {
    "username": "<username for admin>",
    "password": "<password for admin>",
    "email": "<email of admin>",
    "first_name": "<first name>",
    "last_name": "<last name>",
  },
}
```
- Response, Status `201`
```json
{
  "version": "<version string>",
}
```
