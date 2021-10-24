# Author

## Table of Content
- [Sign up a new Author/User `/signup/ POST`](#sign-up-a-new-author-user---signup--post-)
- [View all authors' profile `/authors/ GET`](#view-all-authors--profile---authors--get-)
- [Retrieve an Author's profile `/author/{AUTHOR_ID}/ GET`](#retrieve-an-author-s-profile---author--author-id---get-)
- [Update an Author's profile `/author/{AUTHOR_ID}/ POST`](#update-an-author-s-profile---author--author-id---post-)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>



## Sign up a new Author/User `/signup/ POST`

Request format:
```
{
    "username":"user2",
    "email": "user2@email.com",
    "display_name": "display name"
    "github url": "http://www.github.com/user2"
    "password1": "password",
    "password2": "password"
}
```

Response format:
```
201 Created
{
    "detail": "Signup Successful: Please wait for admin approval.",
    "author_id": "dfc0382a-598a-455a-803b-6318585fbfee"
}
```

A 400 Bad Request is returned if the form is invalid.

## View all authors' profile `/authors/ GET`

Request format: Body is not required

Response format:
```
200 OK
{
    "type": "authors",
    "items": [
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
            "host": "http://127.0.0.1:8000/",
            "displayName": "User 1",
            "url": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
            "github": "",
            "profileImage": ""
        },
        {
            "type": "author",
            "id": "http://127.0.0.1:8000/author/3c54c571-180e-4964-9c91-082cffe3cd8e/",
            "host": "http://127.0.0.1:8000/",
            "displayName": "User 2",
            "url": "http://127.0.0.1:8000/author/3c54c571-180e-4964-9c91-082cffe3cd8e/",
            "github": "",
            "profileImage": ""
        }
    ]
}
```

If there are no author an empty `items` is returned

## Retrieve an Author's profile `/author/{AUTHOR_ID}/ GET`

Request format: Not needed

Response format: 
```
200 OK
{
    "type": "author",
    "id": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
    "host": "http://127.0.0.1:8000/",
    "displayName": "User 1",
    "url": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
    "github": "",
    "profileImage": ""
}
```

## Update an Author's profile `/author/{AUTHOR_ID}/ POST`

* Must be authenticated 

Request format:
```
{
    "displayName": "New User 1",
    "github": "http://www.github.com/newUser1",
    "profileImage": "http://www.github.com/newUser1/profile_image.png"
}
```

Response format:
```
200 OK
{
    "type": "author",
    "id": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
    "host": "http://127.0.0.1:8000/",
    "displayName": "New User 1",
    "url": "http://127.0.0.1:8000/author/dfc0382a-598a-455a-803b-6318585fbfee/",
    "github": "http://www.github.com/newUser1",
    "profileImage": "http://www.github.com/newUser1/profile_image.png"
}
```

A 400 Bad Request is returned if the form is invalid.




