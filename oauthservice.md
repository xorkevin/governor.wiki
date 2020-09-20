# OAuth Service

#### `GET /api/oauth/app/:clientid`
- Gets a app config
- Response: Status `200`
```json
{
  "client_id": "<client id>",
  "name": "<app name>",
  "url": "<app url>",
  "redirect_uri": "<app redirect uri>",
  "logo": "<app logo preview>",
  "time": "<last modified time>",
  "creation_time": "<creation time>"
}
```

#### `GET /api/oauth/app/:clientid/image`
- Gets a app logo
- Response: Status `200`
  - `image/png`

#### `GET /api/oauth/app?amount=<amount>&offset=<offset>`
- Gets all apps
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:read`
- Response: Status `200`
```json
{
  "apps": [
    {
      "client_id": "<client id>",
      "name": "<app name>",
      "url": "<app url>",
      "redirect_uri": "<app redirect uri>",
      "logo": "<app logo preview>",
      "time": "<last modified time>",
      "creation_time": "<creation time>"
    }
  ],
}
```

#### `POST /api/oauth/app`
- Registers a new app
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:write`
- Request:
```json
{
  "name": "<app name>",
  "url": "<app url>",
  "redirect_uri": "<app redirect uri>"
}
```
- Response: Status `201`
```json
{
  "client_id": "<client id>",
  "key": "<client secret>"
}
```

#### `PUT /api/oauth/app/:clientid`
- Modifies an existing app config
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:write`
- Request:
```json
{
  "name": "<app name>",
  "url": "<app url>",
  "redirect_uri": "<app redirect uri>"
}
```
- Response: Status `204`

#### `PUT /api/oauth/app/:clientid/image`
- Upload an app logo
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:write`
- Request:
```
HTML Form multipart/form-data
image: <File(image/png, image/jpeg, image/gif)>
```
- Response: Status `204`

#### `PUT /api/oauth/app/:clientid/rotate`
- Rotates the client secret
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:write`
- Response: Status `200`
```json
{
  "client_id": "<client id>",
  "key": "<client secret>"
}
```

#### `DELETE /api/oauth/app/:clientid`
- Delete an app
- Header: `Authorization: Bearer <access token>`
  - Only accessible by oauth
- Scope: `gov.user.oauth.app:write`
- Response: Status `204`
