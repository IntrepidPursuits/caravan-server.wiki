To remove a user from a car (but not its associated trip), use ```PATCH /signups/:signup_id/leave```.

Requirements:
* User must be authenticated
* User must be signed up for both the trip and the car
   * Signup will have a trip_id column and a car_id column, and will be valid

Sample Request:
```
PATCH /api/v1/signups/81a90702-5336-41b5-9beb-44d88107f7fa/leave HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiOTBhYmMwOS1mNDQ3LTQ2ZmYtYTg3Yy0wMWM0MjUyYWJlZGMiLCJleHAiOjE1MDE0Mjc1MTV9.m99N5_4hD5XE0KENLfEihgtBThq3gs0LdOVgS2WRzf4
Cache-Control: no-cache
Postman-Token: d44e2f43-def3-e932-abe4-09346e8c3da9
```
Sample Response
```
200 OK
```
```
{
    "car": {
        "id": "fd270a62-487c-4390-afac-379ee5e7f541",
        "created_at": "2017-06-29T14:36:04.357Z",
        "updated_at": "2017-06-29T14:36:04.357Z",
        "max_seats": 1,
        "name": "Love Bug",
        "status": "not_started",
        "passengers": [],
        "trip": {
            "id": "72aa6560-a581-4dd8-b5fd-4116f166bb2a",
            "created_at": "2017-06-23T14:38:38.126Z",
            "updated_at": "2017-06-23T14:38:38.126Z",
            "code": "827405",
            "creator": {
                "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "created_at": "2017-06-20T19:12:30.744Z",
                "updated_at": "2017-06-20T19:12:30.744Z",
                "name": "Riki Konikoff"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "123.2341",
            "destination_longitude": "345.2344",
            "name": "African Safari",
            "invite_code": {
                "id": "01067c96-8773-468b-8c78-a5cda3b9d2a4",
                "code": "827405"
            }
        },
        "locations": []
    }
}
```