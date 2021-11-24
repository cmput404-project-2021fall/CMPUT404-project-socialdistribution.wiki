# Comments

## Table of Content

- [Comments](#comments)
  - [Table of Content](#table-of-content)
  - [Getting a list of likes from other authors on a post `/author/{AUTHOR_ID}/post/{POST_ID}/likes GET`](#getting-a-list-of-likes-from-other-authors-on-a-post-authorauthor_idpostpost_idlikes-get)
    - [Formats](#formats)
  - [Getting a list of likes from other authors on a comment `/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}/likes GET`](#getting-a-list-of-likes-from-other-authors-on-a-comment-authorauthor_idpostpost_idcommentscomment_idlikes-get)
    - [Formats](#formats-1)
  - [Getting a list of what public things the author liked `/author/{author_id}/liked GET`](#getting-a-list-of-what-public-things-the-author-liked-authorauthor_idliked-get)
    - [Formats](#formats-2)
  - [Getting the list of posts sent to the author `/author/{AUTHOR_ID}/inbox GET`](#getting-the-list-of-posts-sent-to-the-author-authorauthor_idinbox-get)
    - [Query parameters (Pagination)](#query-parameters-pagination)
    - [Formats](#formats-3)
  - [Add a post to the author's inbox `/author/{AUTHOR_ID}/inbox POST`](#add-a-post-to-the-authors-inbox-authorauthor_idinbox-post)
    - [Formats](#formats-4)
      - [For sending a post](#for-sending-a-post)
    - [For sending a Follow object](#for-sending-a-follow-object)
      - [For liking a post](#for-liking-a-post)
      - [For liking a comment](#for-liking-a-comment)
  - [To clear the author's inbox `/author/{AUTHOR_ID}/inbox DELETE`](#to-clear-the-authors-inbox-authorauthor_idinbox-delete)
    - [Must be authenticated](#must-be-authenticated)
    - [Formats](#formats-5)
  
## Getting a list of likes from other authors on a post `/author/{AUTHOR_ID}/post/{POST_ID}/likes GET`

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "likes",
    "items": [
        {
            "summary": "Jihoon Og Likes your post",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Jihoon Og",
                "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "github": "https://www.github.com/jihoonog",
                "profileImage": "http://www.githdub.com/jihoon.jpg"
            },
            "object": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f"
        }
    ]
}
```

## Getting a list of likes from other authors on a comment `/author/{AUTHOR_ID}/post/{POST_ID}/comments/{COMMENT_ID}/likes GET`

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "likes",
    "items": [
        {
            "summary": "Jihoon Og Likes your comment",
            "type": "Like",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Jihoon Og",
                "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "github": "https://www.github.com/jihoonog",
                "profileImage": "http://www.githdub.com/jihoon.jpg"
            },
            "object": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185"
        }
    ]
}
```

## Getting a list of what public things the author liked `/author/{author_id}/liked GET`

### Formats

**TBD**

## Getting the list of posts sent to the author `/author/{AUTHOR_ID}/inbox GET`

### Query parameters (Pagination)

- `page` What page of the comments list you want to retrieve, if not specified the default is 1.
- `size` How many comments object per page, if not specified the default is 5.

### Formats

**TBD**

## Add a post to the author's inbox `/author/{AUTHOR_ID}/inbox POST`

### Formats

#### For sending a post

**TBD**

### For sending a Follow object

**TDB**

#### For liking a post

Request format:

```json
{
    "summary": "Jihoon Og Likes your post", # Required
    "type": "Like", # Required 
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Jihoon Og",
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "github": "https://www.github.com/jihoonog",
        "profileImage": "http://www.githdub.com/jihoon.jpg"
    }, # Required
    "object": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f" # Required
}
```

Response format:

```json
200 OK
{
    "detail": "Successfully liked object http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f and send to recipient's inbox"
}
```

#### For liking a comment

Request format:

```json
{
    "summary": "Jihoon Og Likes your comment", # Required
    "type": "Like", # Required
    "author": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Jihoon Og",
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "github": "https://www.github.com/jihoonog",
        "profileImage": "http://www.githdub.com/jihoon.jpg"
    }, # Required
    "object": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185" # Required
} 
```

Response format:

```json
200 OK
{
    "detail": "Successfully liked object http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments/a8a208b8-7867-4cda-85e5-96d0e4605185 and send to recipient's inbox"
}
```

## To clear the author's inbox `/author/{AUTHOR_ID}/inbox DELETE`

### Must be authenticated

Must provide User token generated from login in the `Authorization` header

### Formats

Request format: Not Needed

Response format:

```json
200 OK
{
    "detail": "Inbox deleted"
}
```