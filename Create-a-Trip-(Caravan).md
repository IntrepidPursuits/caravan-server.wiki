# POST api/v1/trips


Requirements:
* The user must be authenticated

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlMGI5ZGEzMi0zZmQ1LTQyY2YtYjBkMC00MzNiZDk2NjZjZjAiLCJleHAiOjE1MDIzNzQ5MTB9.8-xDDzXnkDw9W0ysiSLwDv3yfOFEjd2dl5WQu-QB5l8
Cache-Control: no-cache
Postman-Token: b33217e8-e591-1093-3794-67f114e006ab

{ 
	"trip": {
		 "name": "Marjie's New Test Trip",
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
        "id": "612acc67-88a4-42e5-8ec8-b46180e24c6e",
        "created_at": "2017-07-11T14:26:39.864Z",
        "updated_at": "2017-07-11T14:26:39.864Z",
        "cars": [],
        "code": "157335",
        "creator": {
            "id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
            "created_at": "2017-06-22T14:47:24.347Z",
            "updated_at": "2017-06-22T14:47:24.347Z",
            "name": "Caravan Test",
            "google_identity": {
                "id": "9e301a7b-d5e5-4733-97d8-a9f9047005dd",
                "email": "get.in.da.caravan@gmail.com",
                "image": "https://lh6.googleusercontent.com/-MOWYGqyvPSE/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXyeGk5YEJMVe1C_nhPpccvkj_-5qg/s96-c/photo.jpg",
                "provider": "google",
                "uid": "100476217037344565534",
                "user_id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
                "created_at": "2017-06-22T14:47:24.362Z",
                "updated_at": "2017-06-22T18:01:13.264Z"
            }
        },
        "departing_on": "2017-06-29T00:00:00.000Z",
        "destination_address": "150 First St, Cambridge, MA",
        "destination_latitude": "42.3662828",
        "destination_longitude": "-71.0799079",
        "name": "Marjie's New Test Trip"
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