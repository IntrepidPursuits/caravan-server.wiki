# POST api/v1/cars/:car_id/locations

Requirements:
* The user must be authenticated
* The user must be signed up for the car they're adding a location for (and the corresponding trip)
* The car must have a status of "In Transit" or "Arrived"; it cannot add a location if the car is "Not Started"
* The user must be the owner of the car in order for the location to be saved. If a user who is not the owner sends a location, it will not be saved but they will get a 200 OK response.

Sample request (user owns the car):
```
POST /api/v1/cars/dd35c7ba-9a8b-4562-8c1d-38d3af01a507/locations HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJmNDE3ZTdlMi1jNzJjLTRkNjktOTk4NC0xYTM2ZWE2NGY0ZjMiLCJleHAiOjE1MDI1NDcxNjh9.Ph_uzOGxCgg7ZrXfQDzX9NYsdgWWlxp9hb_a48FTZC8
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 191d5021-f983-307e-17b1-e52ec1bd469c

{
	"location": {
        "direction": 53,
		"latitude": 12.5492,
		"longitude": 1.349327
	}
}

```

Sample response (user owns the car):
```
201 Created
```
```
{
    "trip_locations": {
        "trip_id": "b23726dd-5f43-4e60-8d0c-3b04959e690c",
        "last_locations": [
            {
                "id": "93a8b4e8-d614-492b-9c5f-6d7674dea07d",
                "created_at": "2017-07-13T14:27:59.087Z",
                "updated_at": "2017-07-13T14:27:59.087Z",
                "car_id": "dd35c7ba-9a8b-4562-8c1d-38d3af01a507",
                "car_name": "Marjie's Car",
                "direction": 53,
                "latitude": "12.5492",
                "longitude": "1.349327"
            }
        ]
    }
}
```

Sample request (user does NOT own the car):
```
POST /api/v1/cars/dd35c7ba-9a8b-4562-8c1d-38d3af01a507/locations HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlMGI5ZGEzMi0zZmQ1LTQyY2YtYjBkMC00MzNiZDk2NjZjZjAiLCJleHAiOjE1MDI1NDgyNjB9.T5NuzhiAmNfVXg5EJ6_6mNkXR2o65Ib5TCydrw0Phg4
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 70c19f1e-2b65-ef22-78b7-721e03d0841d

{
	"location": {
        "direction": 20,
		"latitude": 30.0,
		"longitude": 40.5
	}
}
```

Sample response (user does NOT own the car):
The location was not updated with the most recent request. If there had not already been any locations for this car or other cars in the trip, ```last_locations``` would return an empty array. 
```
200 OK
```
```
{
    "trip_locations": {
        "trip_id": "b23726dd-5f43-4e60-8d0c-3b04959e690c",
        "last_locations": [
            {
                "id": "93a8b4e8-d614-492b-9c5f-6d7674dea07d",
                "created_at": "2017-07-13T14:27:59.087Z",
                "updated_at": "2017-07-13T14:27:59.087Z",
                "car_id": "dd35c7ba-9a8b-4562-8c1d-38d3af01a507",
                "car_name": "Marjie's Car",
                "direction": 53,
                "latitude": "12.5492",
                "longitude": "1.349327"
            }
        ]
    }
}
```