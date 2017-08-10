# Profile Service

#### `POST /api/profile/:id`
- Create a new profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Request:
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>",
  "image": "<profile picture url>"
}
```
- Response: Status `201`

#### `PUT /api/profile/:id`
- Edit a profile
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Request:
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>",
  "image": "<profile picture url>"
}
```
- Response: Status `204`

#### `PUT /api/profile/:id/image`
- Request to edit a profile image
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner
- Response:
```json
{
  "key": "<profile picture edit key>"
}
```
- Response: Status `204`

#### `POST /api/profile/:id/image/:key`
- Upload a profile image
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

#### `GET /api/profile/:id`
- Get a profile
- Response: Status `200`
```json
{
  "contact_email": "<contact email>",
  "bio": "<user bio>",
  "image": "<profile picture url>"
}
```
