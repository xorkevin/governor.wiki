# Profile Service

#### `POST /api/profile`
- Create a new profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Request:
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>"
}
```
- Response: Status `201`

#### `PUT /api/profile`
- Edit a profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Request:
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>"
}
```
- Response: Status `204`

#### `POST /api/profile/image`
- Upload a profile image
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Request:
```
HTML Form multipart/form-data
image: <File(image/png, image/jpeg, image/gif)>
```
- Response: Status `204`

#### `DELETE /api/profile/:id`
- Edit a profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or admin
- Response: Status `204`

#### `GET /api/profile`
- Get a profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Response: Status `200`
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>",
  "image": "<profile picture preview base64 data uri>"
}
```

#### `GET /api/profile/:id`
- Get a profile
- Response: Status `200`
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>",
  "image": "<profile picture preview base64 data uri>"
}
```

#### `GET /api/profile/image`
- Get a profile picture
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Response: Status `200`
  - `image/jpeg`

#### `GET /api/profile/:id/image`
- Get a profile picture
- Response: Status `200`
  - `image/jpeg`
