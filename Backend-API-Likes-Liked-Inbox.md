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
    - [Must be authenticated](#must-be-authenticated)
    - [Formats](#formats-3)
  - [Add a post to the author's inbox `/author/{AUTHOR_ID}/inbox POST`](#add-a-post-to-the-authors-inbox-authorauthor_idinbox-post)
    - [Formats](#formats-4)
      - [For sending a post](#for-sending-a-post)
        - [Optional* field](#optional-field)
    - [For sending a Follow object](#for-sending-a-follow-object)
    - [For liking a post](#for-liking-a-post)
    - [For liking a comment](#for-liking-a-comment)
  - [To clear the author's inbox `/author/{AUTHOR_ID}/inbox DELETE`](#to-clear-the-authors-inbox-authorauthor_idinbox-delete)
    - [Must be authenticated](#must-be-authenticated-1)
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

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "liked",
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
        },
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

## Getting the list of posts sent to the author `/author/{AUTHOR_ID}/inbox GET`

### Query parameters (Pagination)

- `page` What page of the inbox list you want to retrieve, if not specified the default is 1.
- `size` How many inbox object per page, if not specified the default is 5.

### Must be authenticated

Must provide User token generated from login in the `Authorization` header
### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "inbox",
    "author": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
    "items": [
        {
            "type": "post",
            "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f",
            "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f",
            "title": "First Post",
            "source": "http://127.0.0.1:8000/post/15de0961-7aa3-4595-b3c7-e2b3f227132f",
            "origin": "http://127.0.0.1:8000/post/15de0961-7aa3-4595-b3c7-e2b3f227132f",
            "description": "",
            "contentType": "text/plain",
            "content": "This is a first post",
            "author": {
                "type": "author",
                "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "host": "http://127.0.0.1:8000/",
                "displayName": "Jihoon Og",
                "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
                "github": "https://www.github.com/jihoonog",
                "profileImage": "http://www.githdub.com/jihoon.jpg"
            },
            "categories": [
                "web",
                "tutorial"
            ],
            "comments": "http://127.0.0.1:8000/api/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments",
            "numLikes": 1,
            "published": "2021-11-24T05:56:10.894836Z",
            "visibility": "PUBLIC",
            "unlisted": false
        },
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
        },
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

The inbox will return all posts, friend requests and like objects that has not been clear from the inbox.

## Add a post to the author's inbox `/author/{AUTHOR_ID}/inbox POST`

Note: These endpoints **SHOULD** be used internally by the server and not directly by the author.
Authors could send these objects directly to an author's inbox but will need to define **ALL** of the required fields.

### Formats

There are many different formats for POSTing an object to an author's inbox
#### For sending a post

Request format:

```json
{
    "type": "post", # Required
    "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f", # Required
    "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f", # Required
    "title": "My First Post", # Required
    "source": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f", # Required
    "origin": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f", # Optional*
    "description": "This is my very first post", # Optional
    "contentType": "text/plain", # Required
    "content": "This is my very first post", # Optional
    "author": {
        "type": "author", # Required
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4", # Required
        "host": "http://127.0.0.1:8000/", # Required
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4", # Required
        "displayName": "Jihoon Og", # Optional
        "github": "https://www.github.com/jihoonog", # Optional
        "profileImage": "http://www.githdub.com/jihoon.jpg" # Optional
    }, # Required*
    "categories": ["web", "tutorial"], # Optional
    "comments": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4/posts/15de0961-7aa3-4595-b3c7-e2b3f227132f/comments", # Required
    "published": "2021-10-28T22:05:19.375995Z", # Required
    "visibility": "PUBLIC", # Required
    "unlisted": false # Required
}
```

##### Optional* field

- `origin`: If not defined then it will assume the host address of where we got the post from

### For sending a Follow object

Requesting format:

```json
{
    "type": "Follow", # Required
    "summary": "Greg wants to follow Jihoon Og", # Required
    "actor": {
        "type": "author",
        "id": "http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "url": "http://127.0.0.1:5454/author/1d698d25ff008f7538453c120f581471",
        "host": "http://127.0.0.1:5454/",
        "displayName": "Greg Johnson",
        "github": "http://github.com/gjohnson",
        "profileImage": "https://i.imgur.com/k7XVwpB.jpeg"
    }, # Required
    "object": {
        "type": "author",
        "id": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "url": "http://127.0.0.1:8000/author/b53c3963-09ed-4fa6-a010-9ef246ff90e4",
        "host": "http://127.0.0.1:8000/",
        "displayName": "Jihoon Og",
        "github": "https://www.github.com/jihoonog",
        "profileImage": "http://www.githdub.com/jihoon.jpg"
    } # Required
}
```

Response format:

```json
200 OK
{
    "detail": "Successfully created Friend Request from 1d698d25-ff00-8f75-3845-3c120f581471 to b53c3963-09ed-4fa6-a010-9ef246ff90e4 and send to recipient's inbox"
}
```

or if the request is already in the author's inbox:

```json
200 OK
{
    "detail": "Friend Request from 1d698d25-ff00-8f75-3845-3c120f581471 to b53c3963-09ed-4fa6-a010-9ef246ff90e4 already been sent"
}
```

### For liking a post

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

### For liking a comment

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