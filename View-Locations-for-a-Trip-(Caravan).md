# GET api/v1/trips/:trip_id/locations

This endpoint returns the most recent locations for each car in a trip (same data you get back when you add a location to a car).

Requirements:
* The user must be authenticated

Example request: 
```
GET /api/v1/trips/e855af21-ea03-4bc0-8d6d-d034cff25eb5/locations HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1ZmM3ZWM4ZS1kODFjLTQ4YWQtYTdhYi0zMWIwYmI5YTg3ZmQiLCJleHAiOjE1MDEwNzk3MzJ9.RWHmQE_xkXf8j_rehCrltd62vfqAysZMSGSmag4QPnw
Cache-Control: no-cache
Postman-Token: b6b9f656-4a1b-d672-db53-2c5d458cba2d
```

Example response:
```
200 OK
```
```
{
    "trip_locations": {
        "trip_id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
        "last_locations": [
            {
                "id": "432c1c87-480c-4566-b508-ef06c35524c4",
                "car_id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "latitude": "1.0",
                "longitude": "2.0",
                "created_at": "2017-06-21T18:33:31.889Z",
                "updated_at": "2017-06-21T18:33:31.889Z"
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