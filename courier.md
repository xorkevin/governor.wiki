# Courier Service

## Link

#### `GET /api/courier/link/:linkid` or `GET /link/:linkid`

- redirects to the URL the short link points to
- Response: Status `307`

#### `GET /api/courier/link/:linkid/image` or `GET /link/:linkid/image`

- Get the qr code for the link
- Response: Status `200`
  - `image/png`

#### `GET /api/courier/link?
amount=<amount>&offset=<offset>&asc=<ascending>&creatorid=<creatorid>`

- Get a list of links
- asc: optional, default false, sorts results in ascending or
  descending order
- creatorid: optional, filters the results by creatorid
- Header: `Authorization: Bearer <access token>`
  - Only accessible by admin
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
  - Only accessible by admin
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
  - Only accessible by admin
- Response: Status `204`
