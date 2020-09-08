# Courier Service

## Link

#### `GET /api/courier/link/:linkid` or `GET /link/:linkid`

- redirects to the URL the short link points to
- Response: Status `307`

#### `GET /api/courier/link/:linkid/image` or `GET /link/:linkid/image`

- Get the qr code for the link
- Response: Status `200`
  - `image/png`

#### `GET /api/courier/link?amount=<amount>&offset=<offset>&asc=<ascending>&creatorid=<creatorid>`

- Get a list of links
- asc: optional, default false, sorts results in ascending or
  descending order
- creatorid: optional, filters the results by creatorid
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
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

#### `POST /api/courier/link`
- Create a new link
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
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

#### `DELETE /api/courier/link/:linkid`
- Delete a link
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
- Scope: `gov.courier.link:write`
- Response: Status `204`

#### `GET /api/courier/brand?amount=<amount>&offset=<offset>`

- Get a list of link brands
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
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

#### `GET /api/courier/brand/:brandid/image`

- Get the brand image
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
- Scope: `gov.courier.brand:read`
- Response: Status `200`
  - `image/png`

#### `POST /api/courier/brand`
- Create a new brand
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
- Scope: `gov.courier.brand:write`
- Request:
```
HTML Form multipart/form-data
brandid: string
image: <File(image/png, image/jpeg, image/gif)>
```
- Response: Status `201`

#### `DELETE /api/courier/brand/:brandid`
- Delete a brand
- Header: `Authorization: Bearer <access token>`
  - Only accessible by courier
- Scope: `gov.courier.brand:write`
- Response: Status `204`
