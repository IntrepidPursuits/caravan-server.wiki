# PATCH api/v1/cars/:id/status
You "start" a trip by changing your car's status from 0 to 1 or "not_started" to "in_transit".

Requirements: 
* The user must be authenticated.
* The user must be signed up for the car and the trip it belongs to.

***

Sample Request:
```
PATCH /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785/status HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDhiODllZS1iZWZiLTRiN2QtOGIxNi0xNzRlMWU3NjU0MGEiLCJleHAiOjE1MDE0MzQ0MTd9.iPbnM-zfPeTfa4qMoMB48t4UP9yiMMw_lOgmWTzf4kQ
Cache-Control: no-cache
Postman-Token: 607444ed-dd0f-0fe6-bde2-4cb8831d5c3a

{
	"status": 1
}
```

Alternate Sample Request (using a string):
```
PATCH /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785/status HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDhiODllZS1iZWZiLTRiN2QtOGIxNi0xNzRlMWU3NjU0MGEiLCJleHAiOjE1MDE0MzQ0MTd9.iPbnM-zfPeTfa4qMoMB48t4UP9yiMMw_lOgmWTzf4kQ
Cache-Control: no-cache
Postman-Token: 607444ed-dd0f-0fe6-bde2-4cb8831d5c3a

{
	"status": "in_transit"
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
        "updated_at": "2017-06-30T17:13:02.877Z",
        "max_seats": 1,
        "name": "Tweety",
        "status": "in_transit",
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
        "locations": []
    }
}
```