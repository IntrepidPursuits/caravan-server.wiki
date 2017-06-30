# POST api/v1/signups

Requirements:
* The user must be authenticated
* The user must provide a valid invite code for the trip
* Users cannot sign up for the same trip or car more than once

Notes:
* Currently you can't pass in a car_id when creating a signup, because signing up for a car will be a different step. We can add that in if there is a use case for it.
* We can send back more info in the response (such as info about the trip) if needed

Example request:
```
POST /api/v1/signups HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1ZmM3ZWM4ZS1kODFjLTQ4YWQtYTdhYi0zMWIwYmI5YTg3ZmQiLCJleHAiOjE1MDEwNzk3MzJ9.RWHmQE_xkXf8j_rehCrltd62vfqAysZMSGSmag4QPnw
Cache-Control: no-cache
Postman-Token: 68c735c8-557c-0332-a0c8-81a6ba9efa99

{
	"signup": {
		"trip_id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd"
	},
	"invite_code": "191450"
}
```

Example response:
```
201 Created
```
```
{
    "signup": {
        "id": "505b6d83-2eca-4e4c-b283-f5209d45b9c9",
        "created_at": "2017-06-26T14:36:10.575Z",
        "updated_at": "2017-06-26T14:36:10.575Z",
        "trip_id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
        "user_id": "5fc7ec8e-d81c-48ad-a7ab-31b0bb9a87fd"
    }
}
```