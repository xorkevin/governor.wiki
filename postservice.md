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
  "original": "<original version of post only if edited>",
  "edited": "<true if post was edited>",
  "locked": "<true if post is locked>",
  "up": "<number of upvotes>",
  "down": "<number of downvotes>",
  "absolute": "<absolute score>",
  "score": "<log score>",
  "creation_time": "<creation time>",
}
```

## Comments

#### `POST /api/post/p/:postid/c`
- Create a new comment for the specified post
- Header: `Authorization: Bearer <access token>`
  - Only accessible by users who are not banned from the group
- Request:
```json
{
  "parentid": "<parent item id>",
  "content": "<comment content>"
}
```
- Response: Status `201`
```json
{
  "commentid": "<comment id>"
}
```

#### `PUT /api/post/p/:postid/c/:commentid`
- Edit a comment
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner
- Request:
```json
{
  "content": "<comment content>"
}
```
- Response: Status `204`

#### `PATCH /api/post/p/:postid/c/:commentid/:action`
- Actions on a comment
- Header: `Authorization: Bearer <access token>`
  - Only accessible by users who are not banned from the group
- Request:
  - valid actions: "upvote", "downvote", "rmvote"
- Response: Status `204`

#### `DELETE /api/post/p/:postid/c/:commentid`
- Delete a comment
- Header: `Authorization: Bearer <access token>`
  - Only accessible by the owner, moderators of the group, or admins
- Response: Status `204`

#### `GET /api/post/p/:postid/c?amount=<amount>&offset=<offset>`
- Get comments of a post
- Response: Status `200`
```json
{
  "comments": [
    {
      "commentid": "<comment id>",
      "parentid": "<parent item id>",
      "postid": "<post id>",
      "userid": "<user id>",
      "content": "<comment content>",
      "original,omitempty": "<original version of comment only if edited>",
      "edited": "<true if edited>",
      "up": "<number of upvotes>",
      "down": "<number of downvotes>",
      "absolute": "<absolute score>",
      "score": "<confidence score>",
      "creation_time": "<creation time>"
    }
  ]
}
```

#### `GET /api/post/p/:postid/c/:commentid`
- Get a comment
- Response: Status `200`
```json
{
  "commentid": "<comment id>",
  "parentid": "<parent item id>",
  "postid": "<post id>",
  "userid": "<user id>",
  "content": "<comment content>",
  "original,omitempty": "<original version of comment only if edited>",
  "edited": "<true if edited>",
  "up": "<number of upvotes>",
  "down": "<number of downvotes>",
  "absolute": "<absolute score>",
  "score": "<confidence score>",
  "creation_time": "<creation time>"
}
```

#### `GET /api/post/p/:postid/c/:commentid/children?amount=<amount>&offset=<offset>`
- Get children of a comment
- Response: Status `200`
```json
{
  "comments": [
    {
      "commentid": "<comment id>",
      "parentid": "<parent item id>",
      "postid": "<post id>",
      "userid": "<user id>",
      "content": "<comment content>",
      "original,omitempty": "<original version of comment only if edited>",
      "edited": "<true if edited>",
      "up": "<number of upvotes>",
      "down": "<number of downvotes>",
      "absolute": "<absolute score>",
      "score": "<confidence score>",
      "creation_time": "<creation time>"
    }
  ]
}
```

## Groups

#### `GET /api/post/g/:group?amount=<amount>&offset=<offset>`
- Get posts of a group
- Response: Status `200`
```json
{
  "posts": [
    {
      "postid": "<post id>",
      "userid": "<user id>",
      "group_tag": "<group tag>",
      "title": "<post title>",
      "up": "<number of upvotes>",
      "down": "<number of downvotes>",
      "absolute": "<absolute score>",
      "score": "<log score>",
      "creation_time": "<creation time>"
    }
  ]
}
```
