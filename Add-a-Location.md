# POST api/v1/cars/:car_id/locations

Requirements:
* The user must be authenticated
* The user must be signed up for the car they're adding a location for
* The car must have a status of "In Transit" or "Arrived"; it cannot add a location if the car is "Not Started"

Sample request:
```
POST /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785/locations HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDhiODllZS1iZWZiLTRiN2QtOGIxNi0xNzRlMWU3NjU0MGEiLCJleHAiOjE1MDE0MzQ0MTd9.iPbnM-zfPeTfa4qMoMB48t4UP9yiMMw_lOgmWTzf4kQ
Cache-Control: no-cache
Postman-Token: 94409db8-ac69-5d3e-ccd5-e751078177ec

{
	"location": {
		"latitude": 12.5492,
		"longitude": 1.349327
	}
}
```

Sample response:
```
{
    "trip_locations": {
        "trip_id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
        "last_locations": [
            {
                "id": "c3baa2fc-fb65-4f21-b0db-14bf05e75a4b",
                "created_at": "2017-06-30T17:17:58.968Z",
                "updated_at": "2017-06-30T17:17:58.968Z",
                "car_id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
                "car_name": "Tweety",
                "latitude": "12.5492",
                "longitude": "1.349327",
                "car": {
                    "id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
                    "created_at": "2017-06-27T21:04:04.928Z",
                    "updated_at": "2017-06-30T17:17:13.015Z",
                    "max_seats": 1,
                    "name": "Tweety",
                    "status": "in_transit",
                    "passengers": [
                        {
                            "id": "0d8b89ee-befb-4b7d-8b16-174e1e76540a",
                            "name": "Steve Galbraith",
                            "created_at": "2017-06-27T01:36:47.770Z",
                            "updated_at": "2017-06-27T01:36:47.770Z"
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
                            "name": "Marjie Lam",
                            "google_identity": null
                        },
                        "departing_on": "2017-06-27T00:00:00.000Z",
                        "destination_address": "150 First St, Cambridge, MA",
                        "destination_latitude": "42.3662828",
                        "destination_longitude": "-71.0799079",
                        "name": "Marjie's Test Trip",
                        "invite_code": {
                            "id": "fb60dfe1-d614-4af7-a3e1-eb214d81b5e5",
                            "code": "050920"
                        }
                    }
                }
            }
        ]
    }
}
```