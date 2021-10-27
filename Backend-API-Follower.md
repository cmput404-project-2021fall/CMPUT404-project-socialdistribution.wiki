# Author

## Getting the list of the author's followers `/author/{AUTHOR_ID}/followers GET`

Request format: Not needed

Response format:
```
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

## Deleting a follower from an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} DELETE`

Request format: Not needed

Response format: 
```
200 OK
{
    "detail": "id 1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84 successfully removed"
}
```

## Adding a follower to an author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} PUT`

Request format: Not needed

Response format:
```
200 OK
{
    "detail": "id 1fa9d969-18dc-4b1f-8d1d-99b2f6ae1c84 successfully added"
}
```

## Check if the foreign author is following the author `/author/{AUTHOR_ID}/followers/{FOREIGN_AUTHOR_ID} GET`

Request format: Not needed

Response format:
```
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
