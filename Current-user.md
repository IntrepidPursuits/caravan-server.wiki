# GET /api/v1/current_user

Requirements:
* User must be authenticated
* User may only see their information

Sample request:
```
GET /api/v1/current_user HTTP/1.1
Host: localhost:3000
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
```

Sample response (200- OK):
```
{
    "user": {
        "id": "3649a492-bf05-4478-9073-3897ac09e738",
        "created_at": "2017-09-16T02:22:27Z",
        "updated_at": "2017-09-16T02:22:27Z"
        "email": "rahul@krishnan.com",
    }
}
```

If the user has no token:
```
401 Unauthorized

error_description="No token!"
```

If the user has an expired token:
```
401 Unauthorized

error_description="Expired token!"
```

If the user has an otherwise invalid token:
```
401 Unauthorized

error_description="Invalid token!"
```