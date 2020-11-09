# Courier Service

## Link

#### `GET /api/courier/link/id/:linkid`

- redirects to the URL the short link points to
- Response: Status `307`

#### `GET /api/courier/link/id/:linkid/image`

- Get the qr code for the link
- Response: Status `200`
  - `image/png`

#### `GET /api/courier/link/c/:creatorid?amount=<amount>&offset=<offset>`

- Get a list of links
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.link:read`
- Response: Status `200`
```json
{
  "links": [
    {
      "linkid": "<linkid>",
      "url": "<url>",
      "creatorid": "<creatorid>",
      "creation_time": "<unix time>"
    }
  ]
}
```

#### `POST /api/courier/link/c/:creatorid`
- Create a new link
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.link:write`
- Request
```json
{
  "linkid": "<optional, linkid>",
  "url": "<url>"
}
```
- Response: Status `201`
```json
{
  "linkid": "<linkid>",
}
```

#### `DELETE /api/courier/link/c/:creatorid/id/:linkid`
- Delete a link
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.link:write`
- Response: Status `204`

#### `GET /api/courier/brand/c/:creatorid?amount=<amount>&offset=<offset>`

- Get a list of link brands
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.brand:read`
- Response: Status `200`
```json
{
  "brands": [
    {
      "brandid": "<linkid>",
      "creatorid": "<creatorid>",
      "creation_time": "<unix time>"
    }
  ]
}
```

#### `GET /api/courier/brand/c/:creatorid/id/:brandid/image`

- Get the brand image
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.brand:read`
- Response: Status `200`
  - `image/png`

#### `POST /api/courier/brand/c/:creatorid`
- Create a new brand
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.brand:write`
- Request:
```
HTML Form multipart/form-data
brandid: string
image: <File(image/png, image/jpeg, image/gif)>
```
- Response: Status `201`

#### `DELETE /api/courier/brand/c/:creatorid/id/:brandid`
- Delete a brand
- Header: `Authorization: Bearer <access token>`
  - Only accessible by owner or member
- Scope: `gov.courier.brand:write`
- Response: Status `204`
