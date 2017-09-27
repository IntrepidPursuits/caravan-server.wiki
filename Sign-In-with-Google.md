# GET api/v1/login
A request to authenticate a User against Google's OAuth

```
GET /api/v1/login HTTP/1.1
Host: localhost:3000
Cache-Control: no-cache
Postman-Token: d7d535e3-8132-f5b5-638f-1714f855bd53
```

`{ "token":  "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1NDQwYTVkYy0xYWQxLTQyMDEtOGY4MC1hOTdhZjQwYmZjOGIiLCJleHAiOjE1MDkwNDg0MTh9.9N1WlCwomff-eZvQSAF5t3KvbXRQuJMlnLazQWXL_C4" }`

Sample good response
` 200 OK `
```
{
    "user": {
        "id": "5440a5dc-1ad1-4201-8f80-a97af40bfc8b",
        "first_name": "Blorf",
        "last_name": "McCracken",
        "email": "whomever@gmail.com",
        "google_picture_url": "https://lh5.googleusercontent.com/[...]photo.jpg",
        "google_user_id": "105947[...]",
        "created_at": "2017-09-26T15:41:05Z",
        "updated_at": "2017-09-26T15:41:05Z"
    }
}
```

***

Example: 
bad request with bad token
```
GET /api/v1/login HTTP/1.1
Host: localhost:3000
Authorization: Bearer BLARGH
Cache-Control: no-cache
Postman-Token: 209f25da-36e1-7008-88f0-ceb98e833c5c
```

Bad response
401 Unauthorized