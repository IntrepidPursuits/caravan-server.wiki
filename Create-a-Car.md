# POST api/v1/cars

Requirements:
* The user must be authenticated
* User must be signed up for the car's trip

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
		"trip_id": "72aa6560-a581-4dd8-b5fd-4116f166bb2a",
		"max_seats": 1,
                "name": "Love Bug"
	}
}
```

Example Response:
```
{
    "car": {
        "id": "fd270a62-487c-4390-afac-379ee5e7f541",
        "created_at": "2017-06-29T14:36:04.357Z",
        "updated_at": "2017-06-29T14:36:04.357Z",
        "max_seats": 1,
        "name": "Love Bug",
        "status": "not_started",
        "passengers": [
            {
                "id": "b90abc09-f447-46ff-a87c-01c4252abedc",
                "created_at": "2017-06-23T14:27:57.805Z",
                "updated_at": "2017-06-23T14:27:57.805Z",
                "name": "Riki",
                "email": "kdfhskjhdf"
            }
        ],
        "trip": {
            "id": "72aa6560-a581-4dd8-b5fd-4116f166bb2a",
            "created_at": "2017-06-23T14:38:38.126Z",
            "updated_at": "2017-06-23T14:38:38.126Z",
            "code": "827405",
            "creator": {
                "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "created_at": "2017-06-20T19:12:30.744Z",
                "updated_at": "2017-06-20T19:12:30.744Z",
                "name": "Riki Konikoff"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "123.2341",
            "destination_longitude": "345.2344",
            "name": "African Safari"
        },
        "locations": []
    }
}
```