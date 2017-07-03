# User Service


### New user

#### `POST /api/u/user`
- Stores a new user in cache and sends an email to await confirmation
- Request:
```json
{
  "username": "<username>",
  "password": "<password>",
  "email": "<email>",
  "first_name": "<first name>",
  "last_name": "<last name>"
}
```
- Response: Status `201`
```json
{
  "userid": "<userid>",
  "username": "<username>"
}
```

#### `POST /api/u/user/confirm`
- Stores the new user into the db
- Request:
```json
{
  "key": "<confirmation key>"
}
```
- Response: Status `201`
```json
{
  "userid": "<userid>",
  "username": "<username>"
}
```


### Forgot password

#### `POST /api/u/user/password/forgot`
- Sends an email with a password reset key
- Request:
```json
{
  "username": "<username>"
}
```
- Response: Status `204`

#### `PUT /api/u/user/password/forgot/reset`
- Request:
```json
{
  "key": "<password reset key",
  "new_password": "<new password>"
}
```
- Response: Status `204`


### Get user

#### `GET /api/u/user/id/:id"`
- Response: Status `200`
```json
{
  "username": "<username>",
  "auth_tags": "<auth tags>",
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>"
}
```

#### `GET /api/u/user/id/:id/private`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or admin
- Response: Status `200`
```json
{
  "username": "<username>",
  "auth_tags": "<auth tags>",
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>",
  "userid": "<userid>",
	"email": "<email>"
}
```


### Get sessions

#### `GET /api/u/user/id/:id/sessions`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Response: Status `200`
```json
{
  "active_sessions": [
    {
      "userid": "<userid>",
      "session_id": "<sesssion id>",
      "time": "<session login time>",
      "ip": "<login ip>",
      "user_agent": "<user agent string>"
    }
  ]
}
```

#### `DELETE /api/u/user/id/:id/sessions`
- Request:
```json

```
- Response: Status `204`

#### `PATCH /api/u/user/id/:id/rank`

#### `PUT /api/u/user/id/:id`

#### `PUT /api/u/user/id/:id/email`

#### `PUT /api/u/user/id/:id/password`

#### `DELETE /api/u/user/id/:id`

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
