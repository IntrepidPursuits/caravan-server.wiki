# GET api/v1/trips/:trip_id/locations

This endpoint returns the most recent locations for each car in a trip (same data you get back when you add a location to a car).

Requirements:
* The user must be authenticated

Example request: 
```
GET /api/v1/trips/6ebf7a47-1c96-4376-94a7-d78525b8bfe6/locations HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdW...
Cache-Control: no-cache
Postman-Token: 372c4610-d23c-f366-7c14-77598edb8c2b

```

Example response:
```
200 OK
```
```
{
    "trip_locations": {
        "trip_id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
        "last_locations": [
            {
                "id": "faf59a21-1a2d-4d3e-8b6b-f1f6a7c7cd06",
                "created_at": "2017-06-30T17:19:05.451Z",
                "updated_at": "2017-06-30T17:19:05.451Z",
                "car_id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
                "car_name": "Tweety",
                "latitude": "13.3497234",
                "longitude": "12.349327"
            },
            {
                "id": "1b53b42b-18ea-47f1-8a53-208e38e2d7f3",
                "car_id": "32b2296b-6d69-4a49-9aa7-43e00feeb6bd",
                "latitude": "123.123",
                "longitude": "456.456",
                "created_at": "2017-06-21T19:09:47.648Z",
                "updated_at": "2017-06-21T19:09:47.648Z"
            },
            {
                "id": "2ab585c2-886a-4012-bbd1-d895f5562997",
                "car_id": "52c77de4-444b-4f32-82de-29c9cd8a79af",
                "latitude": "123.456",
                "longitude": "456.789",
                "created_at": "2017-06-26T14:47:58.722Z",
                "updated_at": "2017-06-26T14:47:58.722Z"
            }
        ]
    }
}
```