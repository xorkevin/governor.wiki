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
