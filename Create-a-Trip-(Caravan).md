# POST api/v1/trips

NOTE: Soon, users will automatically be signed up when they create a trip, so the creator will be listed in the list of signed up users in the response.

Requirements:
* The user must be authenticated
* Trip name must be unique

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJmNDE3ZTdlMi1jNzJjLTRkNjktOTk4NC0xYTM2ZWE2NGY0ZjMiLCJleHAiOjE1MDExODA3MTl9.kuEp01aCQnBrOy81A7Yt9uop-gVzRBU4F-bVsKP-FQg
Cache-Control: no-cache
Postman-Token: 1b721d90-1772-4193-1d2a-427ec5430068

{ 
	"trip": {
		 "name": "Marjie's Test Trip",
		 "departing_on": "Tue, 27 Jun 2017",
		 "destination_address": "150 First St, Cambridge, MA",
		 "destination_latitude": "42.3662828",
		 "destination_longitude": "-71.0799079"
	}	
}
```

Example response:
```
201 Created
```

```
{
    "trip": {
        "id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
        "created_at": "2017-06-27T19:15:00.387Z",
        "updated_at": "2017-06-27T19:15:00.387Z",
        "cars": [],
        "code": "050920",
        "creator": {
            "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
            "created_at": "2017-06-27T18:38:39.941Z",
            "updated_at": "2017-06-27T18:38:39.941Z",
            "name": "Marjie Lam",
            "google_identity": null
        },
        "departing_on": "2017-06-27T00:00:00.000Z",
        "destination_address": "150 First St, Cambridge, MA",
        "destination_latitude": "42.3662828",
        "destination_longitude": "-71.0799079",
        "name": "Marjie's Test Trip",
        "signed_up_users": [],
        "invite_code": {
            "id": "fb60dfe1-d614-4af7-a3e1-eb214d81b5e5",
            "code": "050920"
        },
        "signups": [],
        "users": []
    }
}
```

Example Bad Response (when trying to create a trip with a name that has already been taken):
```
422 Unprocessable Entity
```

```
{
    "errors": "Validation failed: Name has already been taken"
}
```