# User Service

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

#### `GET /api/u/user/id/:id/sessions`

#### `DELETE /api/u/user/id/:id/sessions`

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
