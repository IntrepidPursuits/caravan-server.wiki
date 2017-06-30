# GET /api/v1/cars/:id

Requirements:
* User must be logged in
* User must be signed up for the car's trip
* The car must exist (you need a valid car id in order to view a car)
***

Sample Request
```
GET /api/v1/cars/52c77de4-444b-4f32-82de-29c9cd8a79af HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1ZmM3ZWM4ZS1kODFjLTQ4YWQtYTdhYi0zMWIwYmI5YTg3ZmQiLCJleHAiOjE1MDEwNzk3MzJ9.RWHmQE_xkXf8j_rehCrltd62vfqAysZMSGSmag4QPnw
Cache-Control: no-cache
Postman-Token: 629a9a8b-caa5-dc7f-fdc5-860c25f043a7
```

Sample Response
```
200 OK
```
```
{
    "car": {
        "id": "52c77de4-444b-4f32-82de-29c9cd8a79af",
        "created_at": "2017-06-26T14:44:57.837Z",
        "updated_at": "2017-06-26T14:47:39.584Z",
        "max_seats": 1,
        "name": "Speedy",
        "status": "in_transit",
        "passengers": [
            {
                "id": "5fc7ec8e-d81c-48ad-a7ab-31b0bb9a87fd",
                "created_at": "2017-06-26T14:35:14.518Z",
                "updated_at": "2017-06-26T14:35:14.518Z",
                "name": "Mickey Mouse",
                "email": "heyitsmickey@gmail.com"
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