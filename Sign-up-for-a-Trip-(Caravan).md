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
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIzM1ODN9.5mFBxmFUzQwMs0Gb...
Cache-Control: no-cache
Postman-Token: b20d8e31-9929-83b2-4f13-0bc65a69e64c

{
	"signup": {
		"trip_id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6"
	},
	"invite_code": "050920"
}
```

Example response:
```
201 Created
```
```
{
    "signup": {
        "id": "8f86dbb8-2b98-4a1d-b5ba-ea8c7d7b3153",
        "created_at": "2017-06-30T16:54:15.537Z",
        "updated_at": "2017-06-30T16:54:15.537Z",
        "trip_id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
        "user_id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b"
    }
}
```