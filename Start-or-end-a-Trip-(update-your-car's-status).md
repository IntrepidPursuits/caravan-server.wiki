# PATCH api/v1/cars/:id/status
You "start" a trip by changing your car's status from 0 to 1 or "not_started" to "in_transit". You "end" a trip by changing the status to 2 ("arrived").

Requirements: 
* The user must be authenticated.
* The user must be signed up for the car and the trip it belongs to.

***

Example Request:
```
PATCH /api/v1/cars/9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30/status HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDEwODE5MDB9.ETMJyn2Rl9ccX65W_xaZbu00IE9lfGCbyrCfSOKZ5Jo
Cache-Control: no-cache
Postman-Token: add8ccc9-3ddd-8c71-6022-c61cdf29337d

{ "status": 1 }
```

Alternate Example Request (using a string):
```
PATCH /api/v1/cars/9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30/status HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDEwODE5MDB9.ETMJyn2Rl9ccX65W_xaZbu00IE9lfGCbyrCfSOKZ5Jo
Cache-Control: no-cache
Postman-Token: add8ccc9-3ddd-8c71-6022-c61cdf29337d

{ "status": "in_transit" }
```

Example Response:
```
{
    "car": {
        "id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
        "created_at": "2017-06-21T16:29:29.802Z",
        "updated_at": "2017-06-26T15:12:07.521Z",
        "max_seats": 1,
        "name": "Tweety",
        "status": "in_transit",
        "passengers": [
            {
                "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "created_at": "2017-06-21T16:28:55.476Z",
                "updated_at": "2017-06-21T16:28:55.476Z",
                "name": "Marjie Lam",
                "email": "mlam@intrepid.io"
            }
        ],
        "trip": {
            "id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
            "created_at": "2017-06-21T16:29:22.709Z",
            "updated_at": "2017-06-21T16:29:22.709Z",
            "code": "62970a",
            "creator": {
                "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "created_at": "2017-06-21T16:28:55.476Z",
                "updated_at": "2017-06-21T16:28:55.476Z",
                "name": "Marjie Lam"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 sesame st",
            "destination_latitude": "1.233235",
            "destination_longitude": "3.453453",
            "name": "Ski Trip"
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