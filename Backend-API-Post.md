# Post 

## Table of Content

- [Post](#post)
  - [Table of Content](#table-of-content)
  - [Get recent posts of the author `/author/{AUTHOR_ID}/posts/ GET`](#get-recent-posts-of-the-author-authorauthor_idposts-get)
    - [Query parameters (Pagination)](#query-parameters-pagination)
    - [Formats](#formats)
  - [Create a new post `/author/{AUTHOR_ID}/posts/ POST`](#create-a-new-post-authorauthor_idposts-post)
    - [Must be authenticated](#must-be-authenticated)
    - [Formats](#formats-1)
  - [Get the public post based on post's id `/author/{AUTHOR_ID}/posts/{POST_ID} GET`](#get-the-public-post-based-on-posts-id-authorauthor_idpostspost_id-get)
    - [Formats](#formats-2)
  - [Deleting a post `/author/{AUTHOR_ID}/posts/{POST_ID} DELETE`](#deleting-a-post-authorauthor_idpostspost_id-delete)
    - [Must be authenticated](#must-be-authenticated-1)
    - [Formats](#formats-3)
  - [Creating a post with a given post ID `/author/{AUTHOR_ID}/posts/{POST_ID} PUT`](#creating-a-post-with-a-given-post-id-authorauthor_idpostspost_id-put)
    - [Must be authenticated](#must-be-authenticated-2)
    - [Formats](#formats-4)

## Get recent posts of the author `/author/{AUTHOR_ID}/posts/ GET`

### Query parameters (Pagination)

- `page` What page of the post list you want to retrieve, if not specified the default is 1.
- `size` How many post object per page, if not specified the default is 5.

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "items": [
        {
            "type": "post",
            "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
            "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
            "title": "First post",
            "source": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
            "origin": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
            "description": "This is the first post",
            "contentType": "text/plain",
            "content": "This is the first post content",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Main Tester",
                "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
                "github": "https://www.google.com/maintester",
                "profileImage": ""
            },
            "categories": [
                "web",
                "internet"
            ],
            "comments": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
            "commentsSrc":{
                "type": "comments",
                "post": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
                "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
                "comments": [
                    {
                        "type":"comment",
                        "author":{
                            "type":"author",
                            "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                            "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                            "host":"http://127.0.0.1:5454/",
                            "displayName":"Greg Johnson",
                            "github": "http://github.com/gjohnson",
                            "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                        },
                        "comment":"Sick Olde English",
                        "contentType":"text/markdown",
                        "published":"2015-03-09T13:07:04+00:00",
                        "id":"http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments/f6255bb01c648fe967714d52a89e8e9c",
                    }
                ]
            },       
            "published": "2021-10-27T18:17:44.874207Z",
            "visibility": "PUBLIC",
            "unlisted": false
        }
    ]
}
```

## Create a new post `/author/{AUTHOR_ID}/posts/ POST`

### Must be authenticated

Must provide User token generated from login in the `Authorization` header

### Formats

Request format:

```json
{
    "type": "post", # Required
    "title": "First post", # Required
    "description": "This is the first post", # Optional
    "contentType": "text/plain", # Required
    "content": "This is the first post content", # Optional
    "author": { 
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8", 
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profileImage": ""
    }, # Optional (Can use the one provided by the URL)
    "categories": ["web", "tutorial"], # Optional
    "visibility":"PUBLIC", # Optioanl (defaults to PUBLIC)
    "unlisted":false # Optional (default to false)
}
```

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "title": "First post",
    "source": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "origin": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "description": "This is the first post",
    "contentType": "text/plain",
    "content": "This is the first post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profileImage": ""
    },
    "comments": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
    "published": "2021-10-27T18:17:44.874207Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

## Get the public post based on post's id `/author/{AUTHOR_ID}/posts/{POST_ID} GET`

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "title": "First post",
    "source": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "origin": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "description": "This is the first post",
    "contentType": "text/plain",
    "content": "This is the first post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profileImage": ""
    },
    "categories": [
        "test"
    ],
    "comments": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
    "commentsSrc":{
        "type": "comments",
        "post": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
        "comments": [
            {
                "type":"comment",
                "author":{
                    "type":"author",
                    "id":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                    "url":"http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
                    "host":"http://127.0.0.1:5454/",
                    "displayName":"Greg Johnson",
                    "github": "http://github.com/gjohnson",
                    "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
                },
                "comment":"Sick Olde English",
                "contentType":"text/markdown",
                "published":"2015-03-09T13:07:04+00:00",
                "id":"http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8/posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments/f6255bb01c648fe967714d52a89e8e9c",
            }
        ]
    },  
    "published": "2021-10-27T18:17:44.874207Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

## Deleting a post `/author/{AUTHOR_ID}/posts/{POST_ID} DELETE`

### Must be authenticated

Must provide User token generated from login in the `Authorization` header

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "detail": "post id 2c1c6608-afdd-4633-a021-a0a58c20727e successfully removed"
}
```

## Creating a post with a given post ID `/author/{AUTHOR_ID}/posts/{POST_ID} PUT`

### Must be authenticated

Must provide User token generated from login in the `Authorization` header

### Formats

Request format:

```json
{
    "type": "post", # Required
    "title": "Fifth post", # Required
    "description": "This is the fifth post", # Optional
    "contentType": "text/plain", # Optional
    "content": "This is the fifth post content", # Optional
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Main Tester",
        "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "github": "https://www.google.com/maintester",
        "profileImage": ""
    }, # Optional (Can use the one specified in the URI)
    "categories": [
        "test"
    ], # Optional
    "visibility": "PUBLIC", # Optional
    "unlisted": false # Optional
}
```

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97/posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79",
    "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97/posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79",
    "title": "Fifth post",
    "source": "",
    "origin": "",
    "description": "This is the fifth post",
    "contentType": "text/plain",
    "content": "This is the fifth post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Main Tester",
        "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "github": "https://www.google.com/maintester",
        "profileImage": ""
    },
    "categories": [
        "test"
    ],
    "comments": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97/posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79/comments",
    "commentsSrc":{
        "type": "comments",
        "post": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97/posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79",
        "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97/posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79/comments",
        "comments": []
    },
    "published": "2021-10-28T01:40:55.102170Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```
