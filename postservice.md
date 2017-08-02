# Post Service

## Posts

#### `POST /api/post/p/g/:group`
- Create a new post in the specified group
- Header: `Authorization: Bearer <access token>`
  - Only accessible by users who are not banned from the group
- Request:
```json
{
  "title": "<post title>",
	"content": "<post content>"
}
```
- Response: Status `201`
```json
{
  "postid": "<post id>"
}
```

#### `PUT /api/post/p/:postid`
- Edit a post
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Request:
```json
{
	"content": "<post content>"
}
```
- Response: Status `204`

#### `PATCH /api/post/p/:postid/mod/:action`
- Moderator actions on a post
- Header: `Authorization: Bearer <access token>`
  - Only accessible by moderators of the group or admins
- Request:
  - valid actions: "lock", "unlock"
- Response: Status `204`

#### `PATCH /api/post/p/:postid/:action`
- Actions on a post
- Header: `Authorization: Bearer <access token>`
  - Only accessible by users who are not banned from the group
- Request:
  - valid actions: "upvote", "downvote", "rmvote"
- Response: Status `204`

#### `DELETE /api/post/p/:postid`
- Delete a post
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner, moderators of the group, or admins
- Response: Status `204`

#### `GET /api/post/p/:postid`
- Get a post
- Response: Status `200`
```json
{

  "postid": "<post id>",
  "userid": "<user id>",
  "group_tag": "<group tag>",
  "title": "<post title>",
  "content": "<post content>",
  "original": "<original version of the post only if edited>",
  "edited": "<true if post was edited>",
  "locked": "<true if post is locked>",
  "up": "<number of upvotes>",
  "down": "<number of downvotes>",
  "absolute": "<absolute score>",
  "score": "<log score>",
  "creation_time": "<creation time>",
}
```
