# Author

## Table of Content

- [Author](#author)
  - [Table of Content](#table-of-content)
  - [Sign up a new Author/User `/signup/ POST`](#sign-up-a-new-authoruser-signup-post)
    - [Formats](#formats)
  - [View all authors' profile `/authors/ GET`](#view-all-authors-profile-authors-get)
    - [Query parameters (Pagination)](#query-parameters-pagination)
    - [Formats](#formats-1)
  - [Retrieve an Author's profile `/author/{AUTHOR_ID}/ GET`](#retrieve-an-authors-profile-authorauthor_id-get)
    - [Formats](#formats-2)
  - [Update an Author's profile `/author/{AUTHOR_ID}/ POST`](#update-an-authors-profile-authorauthor_id-post)
    - [Must be authenticated](#must-be-authenticated)
    - [Formats](#formats-3)
  
## Sign up a new Author/User `/signup/ POST`

### Formats

Request format:

```json
{
    "username":"user2", # Required
    "displayName": "display name" # Required
    "github url": "http://www.github.com/user2" # Optional
    "password1": "password", # Required
    "password2": "password" # Required
}
```

Response format:

```json
201 Created
{
    "detail": "Signup Successful: Please wait for admin approval.",
    "author_id": "dfc0382a-598a-455a-803b-6318585fbfee",
}
```

A 400 Bad Request is returned if the form is invalid.

## View all authors' profile `/authors/ GET`

### Query parameters (Pagination)

- `page` What page of the author list you want to retrieve, if not specified the default is 1.
- `size` How many author object per page, if not specified the default is 5.

### Formats

Request format: Body is not required

Response format:

```json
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

The list of authors return are in alphabetical order (assuming if the name starts with a capital).

If there are no author an empty `items` is returned

## Retrieve an Author's profile `/author/{AUTHOR_ID}/ GET`

### Formats

Request format: Not needed

Response format:

```json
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

### Must be authenticated

Must provide User token generated from login in the `Authorization` header  

### Formats

Request format:

```json
{
    "displayName": "New User 1", # Optional
    "github": "http://www.github.com/newUser1", # Optional
    "profileImage": "http://www.github.com/newUser1/profile_image.png" # Optional
}
```

All the fields are optional and do not need to be specified in the request, if a field is missing then the corresponding field in the model is not updated.

Response format:

```json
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

The response will be the newly updated field

A 400 Bad Request is returned if the form is invalid.
