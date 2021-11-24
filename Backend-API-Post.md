# Post 

## Table of Content

## Get recent posts of the author `/author/{AUTHOR_ID}/posts/ GET`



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
            "content_type": "text/plain",
            "content": "This is the first post content",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Main Tester",
                "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
                "github": "https://www.google.com/maintester",
                "profile_image": ""
            },
            "comments": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8posts/2b65278e-6489-47e6-8bd6-bb1161f670a7/comments",
            "published": "2021-10-27T18:17:44.874207Z",
            "visibility": "PUBLIC",
            "unlisted": false
        }
    ]
}
```

## Create a new post `/author/{AUTHOR_ID}/posts/ POST`

### Formats

Request format:

```json
{
    "type": "post",
    "title": "First post",
    "description": "This is the first post",
    "content_type": "text/plain",
    "content": "This is the first post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profile_image": ""
    },
    "visibility":"PUBLIC",
    "unlisted":false
}
```

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "title": "First post",
    "source": "",
    "origin": "",
    "description": "This is the first post",
    "content_type": "text/plain",
    "content": "This is the first post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profile_image": ""
    },
    "comments": [],
    "published": "2021-10-27T18:17:44.874207Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

### Get the public post based on post's id `/author/{AUTHOR_ID}/posts/{POST_ID} GET`

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8posts/2b65278e-6489-47e6-8bd6-bb1161f670a7",
    "title": "First post",
    "source": "",
    "origin": "",
    "description": "This is the first post",
    "content_type": "text/plain",
    "content": "This is the first post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "host": "http://127.0.0.1:8000/",
        "displayName": "New Main Tester",
        "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
        "github": "https://www.google.com/maintester",
        "profile_image": ""
    },
    "comments": [],
    "published": "2021-10-27T18:17:44.874207Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```

## Deleting a post `/author/{AUTHOR_ID}/posts/{POST_ID} DELETE`

Request format: Not needed

Response format:

```json
200 OK
{
    "detail": "post id 2c1c6608-afdd-4633-a021-a0a58c20727e successfully removed"
}
```

## Creating a post with a given post ID `/author/{AUTHOR_ID}/posts/{POST_ID} PUT`

Request format:

```json
{
    "type": "post",
    "title": "Fifth post",
    "description": "This is the fifth post",
    "content_type": "text/plain",
    "content": "This is the fifth post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Main Tester",
        "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "github": "https://www.google.com/maintester",
        "profile_image": ""
    },
    "visibility": "PUBLIC",
    "unlisted": false
}
```

Response format:

```json
200 OK
{
    "type": "post",
    "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79",
    "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97posts/81fd4a3b-0d9d-4f80-9146-f9b76d41fd79",
    "title": "Fifth post",
    "source": "",
    "origin": "",
    "description": "This is the fifth post",
    "content_type": "text/plain",
    "content": "This is the fifth post content",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Main Tester",
        "url": "http://127.0.0.1:8000/author/136d7853-9000-4e99-ae2a-ed1fa2959e97",
        "github": "https://www.google.com/maintester",
        "profile_image": ""
    },
    "comments": [],
    "published": "2021-10-28T01:40:55.102170Z",
    "visibility": "PUBLIC",
    "unlisted": false
}
```
