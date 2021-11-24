# Author

## Table of Content

* [Getting the list of the author's followers `/author/{AUTHOR_ID}/followers GET`](#getting-the-list-of-the-authors-followers-authorauthor_idfollowers-get)
* [Deleting a follower from an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} DELETE`](#deleting-a-follower-from-an-author-authorauthor_idfollowersforeign_author_id-delete)
* [Adding a follower to an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} PUT`](#adding-a-follower-to-an-author-authorauthor_idfollowersforeign_author_id-put)
* [Check if the foreign author is following the author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} GET`](#check-if-the-foreign-author-is-following-the-author-authorauthor_idfollowersforeign_author_id-get)

## Getting the list of the author's followers `/author/{AUTHOR_ID}/followers GET`

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "followers",
    "items": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84/",
            "host": "http://127.0.0.1:8000/",
            "displayName": "User 1",
            "url": "http://127.0.0.1:8000/author/1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84/",
            "github": "",
            "profile_image": ""
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/ac8e17ed-f1c9-4651-87b7-98b94bf5a47f",
            "host": "http://127.0.0.1:8000/",
            "displayName": "User 2",
            "url": "http://127.0.0.1:8000/author/ac8e17ed-f1c9-4651-87b7-98b94bf5a47f",
            "github": "",
            "profile_image": ""
        }
    ]
}
```

If `{AUTHOR_ID}` isn't following anybody it will return an empty `items` list.

## Deleting a follower from an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} DELETE`

### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "detail": "id 1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84 successfully removed"
}
```

If `{AUTHOR_ID}` is not found it will return:

```json
404 Not Found
{
    "detail": "Author Not Found"
}
```

If `{FOREIGN_AUTHOR_ID}` is not found it will return:

```json
404 Not Found
{
    "detail": "Following Author Not Found"
}
```

## Adding a follower to an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} PUT`

### Must be authenticated

Must provide User token generated from login in the `Authorization` header  


### Formats

Request format: Not needed

Response format:

```json
200 OK
{
    "detail": "id 1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84 successfully added"
}
```

If `{AUTHOR_ID}` is not found it will return:

```json
404 Not Found
{
    "detail": "Author Not Found"
}
```

If `{FOREIGN_AUTHOR_ID}` is not found it will return:

```json
404 Not Found
{
    "detail": "Following Author Not Found"
}
```

## Check if the foreign author is following the author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} GET`

### Formats 

Request format: Not needed

Response format:

```json
200 OK
{
    "type": "follower",
    "id": "http://127.0.0.1:8000/author/1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84/",
    "host": "http://127.0.0.1:8000/",
    "displayName": "User 1",
    "url": "http://127.0.0.1:8000/author/1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84/",
    "github": "",
    "profile_image": ""
}
```
