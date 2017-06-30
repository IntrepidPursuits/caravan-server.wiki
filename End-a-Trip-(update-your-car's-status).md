# PATCH api/v1/cars/:id/status
You "end" a trip by changing your car's status from 1 to 2 or "in_transit" to "arrived".

Requirements:
* The user must be authenticated
* The user must be signed up for the car and the trip it belongs to


***
Sample Request:
```
PATCH /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785/status HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDhiODllZS1iZWZiLTRiN2QtOGIxNi0xNzRlMWU3NjU0MGEiLCJleHAiOjE1MDE0MzQ0MTd9.iPbnM-zfPeTfa4qMoMB48t4UP9yiMMw_lOgmWTzf4kQ
Cache-Control: no-cache
Postman-Token: 5b26132f-9931-b671-c83e-5c9498b6566f

{
	"status": 2
}
```

Alternate Sample Request (with a string):
```
PATCH /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785/status HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDhiODllZS1iZWZiLTRiN2QtOGIxNi0xNzRlMWU3NjU0MGEiLCJleHAiOjE1MDE0MzQ0MTd9.iPbnM-zfPeTfa4qMoMB48t4UP9yiMMw_lOgmWTzf4kQ
Cache-Control: no-cache
Postman-Token: 5b26132f-9931-b671-c83e-5c9498b6566f

{
	"status": "arrived"
}
```

Sample Response:
```
200 OK
```
```
{
    "car": {
        "id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
        "created_at": "2017-06-27T21:04:04.928Z",
        "updated_at": "2017-06-30T17:14:12.600Z",
        "max_seats": 1,
        "name": "Tweety",
        "status": "arrived",
        "passengers": [
            {
                "id": "0d8b89ee-befb-4b7d-8b16-174e1e76540a",
                "created_at": "2017-06-27T01:36:47.770Z",
                "updated_at": "2017-06-27T01:36:47.770Z",
                "name": "Steve Galbraith",
                "email": "galbernator@gmail.com"
            }
        ],
        "trip": {
            "id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
            "created_at": "2017-06-27T19:15:00.387Z",
            "updated_at": "2017-06-27T19:15:00.387Z",
            "code": "050920",
            "creator": {
                "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
                "created_at": "2017-06-27T18:38:39.941Z",
                "updated_at": "2017-06-27T18:38:39.941Z",
                "name": "Marjie Lam"
            },
            "departing_on": "2017-06-27T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "42.3662828",
            "destination_longitude": "-71.0799079",
            "name": "Marjie's Test Trip"
        },
        "locations": [
            {
                "id": "96afe5a8-635f-47c4-b4b3-d4f3d0b2f5fe",
                "car_id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "latitude": "3.492",
                "longitude": "4.103",
                "created_at": "2017-06-21T17:54:56.074Z",
                "updated_at": "2017-06-21T17:54:56.074Z"
            },
            {
                "id": "089319cc-c3e6-4b18-a377-cbeb6662d706",
                "car_id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "latitude": "1.0",
                "longitude": "2.0",
                "created_at": "2017-06-21T18:33:08.242Z",
                "updated_at": "2017-06-21T18:33:08.242Z"
            },
            {
                "id": "432c1c87-480c-4566-b508-ef06c35524c4",
                "car_id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "latitude": "1.0",
                "longitude": "2.0",
                "created_at": "2017-06-21T18:33:31.889Z",
                "updated_at": "2017-06-21T18:33:31.889Z"
            }
        ]
    }
}
```