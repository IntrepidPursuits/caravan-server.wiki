# POST api/v1/trips


Requirements:
* The user must be authenticated

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJmNDE3ZTdlMi1jNzJjLTRkNjktOTk4NC0xYTM2ZWE2NGY0ZjMiLCJleHAiOjE1MDExODA3MTl9.kuEp01aCQnBrOy81A7Yt9uop-gVzRBU4F-bVsKP-FQg
Cache-Control: no-cache
Postman-Token: 5d741306-032c-d8e1-dcba-e5fac28addd0

{ 
	"trip": {
		 "name": "Marjie's Other Test Trip",
		 "departing_on": "Fri, 29 Jun 2017",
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
        "id": "b23726dd-5f43-4e60-8d0c-3b04959e690c",
        "created_at": "2017-06-30T18:57:31.747Z",
        "updated_at": "2017-06-30T18:57:31.747Z",
        "cars": [],
        "code": "652422",
        "creator": {
            "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
            "created_at": "2017-06-27T18:38:39.941Z",
            "updated_at": "2017-06-27T18:38:39.941Z",
            "name": "Marjie Lam",
            "google_identity": null
        },
        "departing_on": "2017-06-29T00:00:00.000Z",
        "destination_address": "150 First St, Cambridge, MA",
        "destination_latitude": "42.3662828",
        "destination_longitude": "-71.0799079",
        "name": "Marjie's Other Test Trip",
        "signed_up_users": [
            {
                "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
                "name": "Marjie Lam",
                "created_at": "2017-06-27T18:38:39.941Z",
                "updated_at": "2017-06-27T18:38:39.941Z"
            }
        ]
    }
}
```

Example Bad Request:
```
POST /api/v1/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJmNDE3ZTdlMi1jNzJjLTRkNjktOTk4NC0xYTM2ZWE2NGY0ZjMiLCJleHAiOjE1MDExODA3MTl9.kuEp01aCQnBrOy81A7Yt9uop-gVzRBU4F-bVsKP-FQg
Cache-Control: no-cache
Postman-Token: 3a751746-91a6-e819-52a8-84917824c064

{ 
	"trip": {
		
	}
}
```

Example Bad Response:
```
400 Bad Request
```

```
{
    "errors": "param is missing or the value is empty: trip"
}
```