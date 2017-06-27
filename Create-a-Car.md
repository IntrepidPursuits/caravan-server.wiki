# POST api/v1/cars

NOTE: In the future, this will automatically sign up a user to be in that car, so the response will include the current user in the list of passengers.

Requirements:
* The user must be authenticated

Example Request:
```
POST /api/v1/cars HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDA4MzU3NDV9.K3-qto4hrCm9OIXO7NFHDrTYjIVol7DGB-O0Q93naKc
Cache-Control: no-cache
Postman-Token: a0615c58-6ed2-9d4e-629a-4c3d026dd02a

{
	"car": {
		"trip_id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
		"max_seats": 1,
                "name": "Love Bug"
	}
}
```

Example Response:
```
{
    "car": {
        "id": "7d9c65f0-250e-4f4c-9fe5-3720b7506620",
        "created_at": "2017-06-23T20:37:33.212Z",
        "updated_at": "2017-06-23T20:37:33.212Z",
        "max_seats": 1,
        "name": "Love Bug",
        "status": "not_started",
        "passengers": [],
        "trip": {
            "id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
            "created_at": "2017-06-23T18:49:42.256Z",
            "updated_at": "2017-06-23T18:49:42.256Z",
            "code": "191450",
            "creator": {
                "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "created_at": "2017-06-21T16:28:55.476Z",
                "updated_at": "2017-06-21T16:28:55.476Z",
                "name": "Marjie Lam"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "123.2341",
            "destination_longitude": "345.2344",
            "name": "Intrepid BBQ"
        },
        "locations": []
    }
}
```