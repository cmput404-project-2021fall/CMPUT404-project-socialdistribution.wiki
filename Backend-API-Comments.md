# Comments

## Table of Content

- [Comments](#comments)
  - [Table of Content](#table-of-content)
  - [Getting the list of comments on a post `/author/{AUTHOR_ID}/posts/{POST_ID}/comments GET`](#getting-the-list-of-comments-on-a-post-authorauthor_idpostspost_idcomments-get)
    - [Query parameters (Pagination)](#query-parameters-pagination)
    - [Formats](#formats)
  - [Adding a comment to a post `/author/{AUTHOR_ID}/posts/{POST_ID}/comments POST`](#adding-a-comment-to-a-post-authorauthor_idpostspost_idcomments-post)
    - [Formats](#formats-1)
      - [Optional* fields](#optional-fields)
  
## Getting the list of comments on a post `/author/{AUTHOR_ID}/posts/{POST_ID}/comments GET`

### Query parameters (Pagination)

- `page` What page of the comments list you want to retrieve, if not specified the default is 1.
- `size` How many comments object per page, if not specified the default is 5.

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "comments",
    "page": 1,
    "size": 1,
    "post": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f",
    "comments": [
        {
            "type": "comment",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Jihoon Og",
                "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "github": "https://www.github.com/jihoonog",
                "profileImage": "http://www.githdub.com/jihoon.jpg"
            },
            "comment": "Wow Such comment",
            "contentType": "text/plain",
            "published": "2021-11-24T06:34:14.493362Z",
            "numLikes": 0,
            "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185"
        }
    ]
}
```

## Adding a comment to a post `/author/{AUTHOR_ID}/posts/{POST_ID}/comments POST`

### Formats

Request format:

```json
{
    "type": "comment", # Required
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Jihoon Og",
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "github": "https://www.github.com/jihoonog",
        "profileImage": "http://www.githdub.com/jihoon.jpg"
    }, # Required
    "comment": "Wow Such comment", # Required
    "contentType": "text/plain", # Optional*
    "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185" # Optional*
}
```
#### Optional* fields

- `contentType`: If not defined then it is assumes `text/plain`
- `id`: If not defined then it will generate a new id and assume that a new post is being added to the post

Response format:

```json
201 Created
{
    "type": "comment",
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Jihoon Og",
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "github": "https://www.github.com/jihoonog",
        "profileImage": "http://www.githdub.com/jihoon.jpg"
    },
    "comment": "Wow Such comment",
    "contentType": "text/plain",
    "published": "2021-11-24T06:34:14.493362Z",
    "numLikes": 0,
    "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185"
}
```
