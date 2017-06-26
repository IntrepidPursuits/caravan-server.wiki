You "start" a trip by changing your car's status from 0 to 1 or "not_started" to "in_transit". The relevant HTTP request is ```PATCH api/v1/cars/:id/status```.


Requirements: 
* User must be logged in (this will be added to the sample request when this feature is merged into master).
* User must be signed up for the car and the trip it belongs to.

***

Sample Request
```
POST /api/v1/cars/ed06db29-49cd-4744-8def-3200e90bb339/status HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 219b5158-f81c-a75a-8977-fb89fb83fe64

{ "status": 1 }
```
Alternate Sample Request
```
POST /api/v1/cars/ed06db29-49cd-4744-8def-3200e90bb339/status HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 219b5158-f81c-a75a-8977-fb89fb83fe64

{ "status": "in_transit" }
```
Sample Response
```
{
    "car": {
        "id": "ed06db29-49cd-4744-8def-3200e90bb339",
        "max_seats": 1,
        "name": "My Car",
        "status": "in_transit",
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