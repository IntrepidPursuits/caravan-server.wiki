View a user's trips at the ```/api/v1/users/:user_id/trips``` endpoint.

Requirements:
* User must be logged in
***

Sample Request:
```
GET /api/v1/users/05c541c9-841b-4152-85c6-82cf60ca5e92/trips HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 92b8c21c-9109-a227-6b43-dcfdb8877807
```
Sample Response:
```
{
    "trips": [
        {
            "id": "67944e41-94b8-4771-81d5-0ef166e98858",
            "created_at": "2017-06-21T19:47:07.923Z",
            "updated_at": "2017-06-21T19:47:07.923Z",
            "code": "294820",
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 Main St",
            "destination_latitude": "1.37345",
            "destination_longitude": "2.284735",
            "name": "My Trip"
        }
    ]
}
```