```GET /api/v1/cars/:id```

Requirements:
* User must be logged in
* User must be signed up for the car's trip
* The car must exist (you need a valid car id in order to view a car)
***

Sample Request
```
GET /api/v1/cars/ed06db29-49cd-4744-8def-3200e90bb339 HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: d0b6e50c-fff4-dc00-0975-bb8bb1d5b91e
```
Sample Response
```
{
    "car": {
        "id": "ed06db29-49cd-4744-8def-3200e90bb339",
        "max_seats": 1,
        "name": "My Car",
        "status": "not_started",
        "passengers": [],
        "trip": {
            "code": "294820",
            "creator": {
                "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "name": "Riki Konikoff"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 Main St",
            "destination_latitude": "1.37345",
            "destination_longitude": "2.284735",
            "id": "67944e41-94b8-4771-81d5-0ef166e98858",
            "name": "My Trip"
        },
        "locations": []
    }
}
```