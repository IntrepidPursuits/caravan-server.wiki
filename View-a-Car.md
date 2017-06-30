# GET /api/v1/cars/:id

Requirements:
* User must be authenticated
* User must be signed up for the car's trip
* The car must exist (you need a valid car id in order to view a car)
***

Sample Request
```
GET /api/v1/cars/e0fedfcf-b397-4abc-b24e-1acb9ce4b785 HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIw...
Cache-Control: no-cache
Postman-Token: 105ca80a-b569-b782-5a1d-6b51b76a2f52
```

Sample Response
```
200 OK
```
```
{
    "car": {
        "id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
        "created_at": "2017-06-27T21:04:04.928Z",
        "updated_at": "2017-06-27T21:04:04.928Z",
        "max_seats": 1,
        "name": "Tweety",
        "status": "not_started",
        "passengers": [],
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