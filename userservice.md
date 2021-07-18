# User Service

## User

### New user

#### `POST /api/u/user`
- Stores a new user in approvals and sends an email to await confirmation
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
  "userid": "<userid>",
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

#### `GET /api/u/user/approvals?amount=<amount>&offset=<offset>`
- Gets a list of user approvals
- Header: `Authorization: Bearer <access token>`
  - Only accessible by user
- Scope: `gov.user.approval:read`
- Response: Status `200`
```json
{
  "approvals": [
    {
      "userid": "<userid>",
      "username": "<username>",
      "first_name": "<first name>",
      "last_name": "<last name>",
      "creation_time": "<user creation time>",
      "email": "<email>"
    }
  ]
}
```

#### `POST /api/u/user/approvals/id/:id`
- Approves a new user request and sends an email to verify the account
- Header: `Authorization: Bearer <access token>`
  - Only accessible by user
- Scope: `gov.user.approval:write`
- Response: Status `204`

#### `DELETE /api/u/user/approvals/id/:id`
- Deletes a new user request
- Header: `Authorization: Bearer <access token>`
  - Only accessible by user
- Scope: `gov.user.approval:write`
- Response: Status `204`

#### `DELETE /api/u/user/id/:id`
- deletes the user, user apikeys, and all sessions from cache
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:delete`
- Request:
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "password": "<password>"
}
```
- Response: Status `204`


### Get user

#### `GET /api/u/user/id/:id`
- Response: Status `200`
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "roles": ["<role>"],
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<unix time>"
}
```

#### `GET /api/u/user/name/:username`
- Response: Status `200`
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "roles": ["<role>"],
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>"
}
```

#### `GET /api/u/user/id/:id/private`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by admin
- Scope: `gov.user.admin:read`
- Response: Status `200`
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "roles": ["<role>"],
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>",
  "email": "<email>",
  "otp_enabled": "<bool>"
}
```

#### `GET /api/u/user/name/:username/private`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by admin
- Scope: `gov.user.admin:read`
- Response: Status `200`
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "roles": ["<role>"],
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>",
  "email": "<email>",
  "otp_enabled": "<bool>"
}
```

#### `GET /api/u/user`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:read`
- Response: Status `200`
```json
{
  "userid": "<userid>",
  "username": "<username>",
  "roles": ["<role>"],
  "first_name": "<first name>",
  "last_name": "<last name>",
  "creation_time": "<user creation time>",
  "email": "<email>",
  "otp_enabled": "<bool>"
}
```

#### `GET /api/u/user/roles?prefix=<prefix>&amount=<amount>&offset=<offset>`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:read`
- Response: Status `200`
```json
{
  "roles": ["<role>"]
}
```

#### `GET /api/u/user/roleint?roles=<comma,separated,roles>`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:read`
- Response: Status `200`
```json
{
  "roles": ["<role>"]
}
```

#### `GET /api/u/user/id/:id/roles?prefix=<prefix>&amount=<amount>&offset=<offset>`
- Response: Status `200`
```json
{
  "roles": ["<role>"]
}
```

#### `GET /api/u/user/id/:id/roleint?roles=<comma,separated,roles>`
- Response: Status `200`
```json
{
  "roles": ["<role>"]
}
```

#### `GET /api/u/user/role/:role?amount=<amount>&offset=<offset>`
- Get all users of a role
- Response: Status `200`
```json
{
  "users": [
    "<list of userids>"
  ]
}
```

#### `GET /roles/invitation?amount=<amount>&offset=<offset>`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:read`
- Response: Status `200`
```json
{
  "invitations": [
    {
      "userid": "<userid>",
      "role": "<role>",
      "invited_by": "<invited by userid>",
      "creation_time": "<invitation creation time>",
    }
  ]
}
```

#### `POST /roles/invitation/:role/accept`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:write`
- Response: Status `204`

#### `DELETE /roles/invitation/:role`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.account:write`
- Response: Status `204`

#### `GET /role/:role/invitation?amount=<amount>&offset=<offset>`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by role mod
- Scope: `gov.user.admin:read`
- Response: Status `200`
```json
{
  "invitations": [
    {
      "userid": "<userid>",
      "role": "<role>",
      "invited_by": "<invited by userid>",
      "creation_time": "<invitation creation time>",
    }
  ]
}
```

#### `DELETE /role/:role/invitation/id/:id`
- Header: `Authorization: Bearer <access token>`
  - Only accessible by role mod
- Scope: `gov.user.admin:write`
- Response: Status `204`

#### `GET /api/u/user/all?amount=<amount>&offset=<offset>`
- Get user information
- Header: `Authorization: Bearer <access token>`
  - Only accessible by admin
- Scope: `gov.user.admin:read`
- Response: Status `200`
```json
{
  "users": [
    {
      "userid": "<userid>",
      "username": "<username>",
      "email": "<email>"
    }
  ]
}
```

#### `GET /api/u/user/ids?ids=<comma,separated,userids>`
- Get public user information
- Response: Status `200`
```json
{
  "users": [
    {
      "userid": "<userid>",
      "username": "<username>",
      "first_name": "<first_name>",
      "last_name": "<last_name>"
    }
  ]
}
```


### Get sessions

#### `GET /api/u/user/sessions?amount=<amount>&offset=<offset>`
- gets all refresh token sessions
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.session:read`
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

#### `DELETE /api/u/user/sessions`
- deletes the specified sessions from the cache
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Scope: `gov.user.session:write`
- Request:
```json
{
  "session_ids": ["<session id>"]
}
```
- Response: Status `204`


### Edit user

#### `PUT /api/u/user`
- updates the user
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "username": "<username>",
  "first_name": "<first name>",
  "last_name": "<last name>"
}
```
- Response: Status `204`

#### `PATCH /api/u/user/id/:id/rank`
- updates the user rank
- Header: `Authorization: Bearer <access token>`
  - Only accessible by allowed parties depending on the ranks added and removed
- Scope: `gov.user.admin:write`
- Request:
```json
{
  "add": ["<role>"],
  "remove": ["<role>"]
}
```
- Response: Status `204`

#### `PUT /api/u/user/email`
- sends an email to the new address for verification
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "email": "<email>",
  "password": "<password>"
}
```
- Response: Status `204`

#### `PUT /api/u/user/email/verify`
- verifies the new email address
- Request:
```json
{
  "userid": "<userid>",
  "key": "<key>",
  "password": "<password>"
}
```
- Response: Status `204`

#### `PUT /api/u/user/otp`
- enable otp 2fa
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "alg": "<one of SHA1, SHA256, or SHA512>",
  "digits": "<one of 6 or 8>"
}
```
- Response: Status `200`
```json
{
  "uri": "<qr code key uri>",
  "backup": "<backup code>",
  "password": "<password>"
}
```

#### `PUT /api/u/user/otp/verify`
- verifies the new otp secret
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "code": "<otp code>"
}
```
- Response: Status `204`

#### `DELETE /api/u/user/otp`
- removes otp 2fa
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "code": "<otp code>",
  "backup": "<or optionally provide backup code>",
  "password": "<password>"
}
```
- Response: Status `204`

#### `PUT /api/u/user/password`
- updates the user password
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.account:write`
- Request:
```json
{
  "new_password": "<new password>",
  "old_password": "<old password>"
}
```
- Response: Status `204`


### Forgot password

#### `PUT /api/u/user/password/forgot`
- Sends an email with a password reset key
- Request:
```json
{
  "username": "<username or email>"
}
```
- Response: Status `204`

#### `PUT /api/u/user/password/forgot/reset`
- Request:
```json
{
  "userid": "<userid>",
  "key": "<password reset key>",
  "new_password": "<new password>"
}
```
- Response: Status `204`


## Auth

#### `POST /api/u/auth/login`
- logs in the user and uses the same session if provided and valid else creates a new session
- Request:
```json
{
  "username": "<username or email>",
  "password": "<password>",
  "session_token": "<optional session token in req body>"
}
```
- Response: Status `200`
```json
{
  "valid": "<true if successful>",
  "refresh": true,
  "access_token": "<access token>",
  "refresh_token": "<refresh token>",
  "session_token": "<session_token>",
  "claims": {
    "exp": "<expiration time>",
    "iat": "<issued time>",
    "sub": "<userid>",
    "auth_time": "<auth time>",
  },
}
```

#### `POST /api/u/auth/exchange`
- returns a new access token from a refresh token
- Request:
```json
{
  "refresh_token": "<refresh token>"
}
```
- Response: Status `200`
```json
{
  "valid": "<true if successful>",
  "refresh": "<true if session refreshed>",
  "access_token": "<access_token>",
  "refresh_token": "<refresh token>",
  "session_token": "<session token>",
  "claims": {
    "exp": "<expiration time>",
    "iat": "<issued time>",
    "sub": "<userid>",
    "auth_time": "<auth time>",
  },
}
```

#### `POST /api/u/auth/refresh`
- returns a new refresh token from a refresh token and invalidates the provided one
- Request:
```json
{
  "refresh_token": "<refresh token>"
}
```
- Response: Status `200`
```json
{
  "valid": "<true if successful>",
  "refresh": true,
  "access_token": "<access_token>",
  "refresh_token": "<refresh_token>",
  "session_token": "<session token>",
  "claims": {
    "exp": "<expiration time>",
    "iat": "<issued time>",
    "sub": "<userid>",
    "auth_time": "<auth time>",
  },
}
```

#### `POST /api/u/auth/id/:id/exchange`
- returns a new access token from a refresh token
- Request:
```json
{
  "refresh_token": "<refresh token>"
}
```
- Response: Status `200`
```json
{
  "valid": "<true if successful>",
  "refresh": "<true if session refreshed>",
  "access_token": "<access_token>",
  "refresh_token": "<refresh token>",
  "session_token": "<session token>",
  "claims": {
    "exp": "<expiration time>",
    "iat": "<issued time>",
    "sub": "<userid>",
    "auth_time": "<auth time>",
  },
}
```

#### `POST /api/u/auth/id/:id/refresh`
- returns a new refresh token from a refresh token and invalidates the provided one
- Request:
```json
{
  "refresh_token": "<refresh token>"
}
```
- Response: Status `200`
```json
{
  "valid": "<true if successful>",
  "refresh": true,
  "access_token": "<access_token>",
  "refresh_token": "<refresh_token>",
  "session_token": "<session token>",
  "claims": {
    "exp": "<expiration time>",
    "iat": "<issued time>",
    "sub": "<userid>",
    "auth_time": "<auth time>",
  },
}
```

#### `POST /api/u/auth/logout`
- deletes the session
- Request:
```json
{
  "refresh_token": "<refresh token>"
}
```
- Response: Status `204`


## Apikey

#### `GET /api/u/apikey?amount=<amount>&offset=<offset>`
- gets apikeys
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.apikey:read`
- Response: Status `200`
```json
{
  "apikeys": [
    {
      "keyid": "<keyid>",
      "scope": "<space delimited scopes>",
      "name": "<name>",
      "desc": "<description>",
      "time": "<time>"
    }
  ]
}
```

#### `POST /api/u/apikey`
- creates a new apikey
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.apikey:write`
- Request:
```json
{
  "scope": "<space delimited scopes>",
  "name": "<name>",
  "desc": "<description>",
}
```
- Response: Status `201`
```json
{
  "keyid": "<keyid>",
  "key": "<key>",
}
```

#### `PUT /api/u/apikey/id/:id`
- updates an apikey
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.apikey:write`
- Request:
```json
{
  "scope": "<space delimited scopes>",
  "name": "<name>",
  "desc": "<description>",
}
```
- Response: Status `204`

#### `PUT /api/u/apikey/id/:id/rotate`
- rotates an apikey
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.apikey:write`
- Response: Status `200`
```json
{
  "keyid": "<keyid>",
  "key": "<key>",
}
```

#### `DELETE /api/u/apikey/id/:id`
- deletes an apikey
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Scope: `gov.user.apikey:write`
- Response: Status `204`

#### `Any /api/u/apikey/check?roles=<roles>&scope=<space delimited scopes>`
- checks if an apikey has permissions
- useful for terminating forward auth
- Header: `Authorization: Basic <basic auth>`
- Response: Status `200`
```json
{
  "message": "OK",
}
```
