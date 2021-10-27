# Post 

## Table of Content

## Get recent posts of the author `/author/{AUTHOR_ID}/posts/ GET`

Request format: Not needed

Response format: 
```
200 OK
{
    "items": [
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
                "displayName": "Main Tester",
                "url": "http://127.0.0.1:8000/author/01a6cfde-f3d6-40d5-9d08-eaefc1a92da8",
                "github": "https://www.google.com/maintester",
                "profile_image": ""
            },
            "comments": [],
            "published": "2021-10-27T18:17:44.874207Z",
            "visibility": "PUBLIC",
            "unlisted": false
        }
    ]
}
```

## Create a new post `/author/{AUTHOR_ID}/posts/ POST`

Request format:
```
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
```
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
```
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

