# POST api/v1/cars/:car_id/locations

Requirements:
* The user must be authenticated
* The user must be signed up for the car they're adding a location for
* The car must have a status of "In Transit" or "Arrived"; it cannot add a location if the car is "Not Started"

Sample request:
```
POST /api/v1/cars/7d9c65f0-250e-4f4c-9fe5-3720b7506620/locations HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDA4MzU3NDV9.K3-qto4hrCm9OIXO7NFHDrTYjIVol7DGB-O0Q93naKc
Cache-Control: no-cache
Postman-Token: c8486f69-2d38-09b2-93c7-348ff400e5fe

{
	"location": {
		"latitude": 123.01,
		"longitude": 460.3
	}
}
```

Sample response:
```
{
    "trip_locations": {
        "trip_id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
        "last_locations": [
            {
                "id": "601af3bb-7363-4f35-af21-e92207e76828",
                "car_id": "7d9c65f0-250e-4f4c-9fe5-3720b7506620",
                "latitude": "123.01",
                "longitude": "460.3",
                "created_at": "2017-06-23T20:56:04.146Z",
                "updated_at": "2017-06-23T20:56:04.146Z"
            },
            null
        ]
    }
}
```