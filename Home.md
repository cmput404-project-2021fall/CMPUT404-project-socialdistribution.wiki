Welcome to the CMPUT404-project-socialdistribution wiki!

## Table of Content
- [Table of Content](#table-of-content)
- [Frontend UI and Functionality](#frontend-ui-and-functionality)
- [API](#api)
  - [Required Headers for API requests](#required-headers-for-api-requests)

## Frontend UI and Functionality

[Frontend UI and Functionality](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Frontend-UI-and-Functionality)

## API

### Required Headers for API requests

All HTTP requests **MUST** have these headers

```json
"Authorization" : "Token <user token>"
"Content-type": "application/json"
```

For node to node communications, foreign servers must use basic auth the token provided by the server admin to gain access to the server.
They **must** provide these HTTP request headers below:

```json
"Authorization" : "Basic <server token>"
"Content-type": "application/json"
```

We are using DRF Token Authentication for authorizations and permissions so include the `Authorization` header with the user token that was generated from the login view. The Author/User must be successfully login to the site to generate the token. The token is destroyed when the Author/User logout.

All REST API calls to the server must be prefixed with `/api` in the url. Below is all the links to the different APIs.

[Backend API Author and User](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Backend-API-Author-and-User)

[Backend API Follower](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Backend-API-Follower)

[Backend API Post](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Backend-API-Post)

[Backend API Comments](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Backend-API-Comments)

[Backend API Likes Liked Inbox](https://github.com/cmput404-project-2021fall/CMPUT404-project-socialdistribution/wiki/Backend-API-Likes-Liked-Inbox)