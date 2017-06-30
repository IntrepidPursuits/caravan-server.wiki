You join a car in a trip with ```PATCH /signups/:id```. You will pass in an access token and a Signup, and the server will add the current User to the Car by adding the Car's id to the relevant Signup.

Required:
* Authorized user
* User is already signed up for the trip (there is already a Signup tying the user to the trip)
* The car exists, and belongs to the correct trip
* As of right now, only one user can sign up for a given car; if that changes in the future, this endpoint will need to certify that the number of users in the car does not exceed the number specified in Car.max_seats.

Notes:
* If the current user is already signed up for a car in this trip, you can still submit a request to this endpoint
  * If they are signed up for a different car than the one they pass in, it will move them from one car to the next. **If you need to alert them in some way that they are leaving one car to join another, the front end will be in charge of such messaging**
  * If they are already signed up for the exact car they are trying to join, nothing will happen. No error but also no action.
***
Sample Request:
```
PATCH /api/v1/signups/7c2b82d2-fd92-4f2c-8f5e-1e39a34dbddc HTTP/1.1
Host: localhost:3000
Authorization: Bearer some_actual_access_token
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 282729ca-6e6e-ae74-ba5d-6b72b720c5fa

{
      "signup": {
		"trip_id": "67944e41-94b8-4771-81d5-0ef166e98858",
		"car_id": "d6f0d1ae-8ec9-4dc8-896e-b0a60b37848a"
      }
}
```

Sample Response:
```
200 OK
```
```
{
    "car": {
        "id": "d6f0d1ae-8ec9-4dc8-896e-b0a60b37848a",
        "created_at": "2017-06-26T21:01:05.890Z",
        "updated_at": "2017-06-26T21:01:05.890Z",
        "max_seats": 1,
        "name": "Boogy Baby",
        "status": "not_started",
        "passengers": [
            {
                "id": "b90abc09-f447-46ff-a87c-01c4252abedc",
                "created_at": "2017-06-23T14:27:57.805Z",
                "updated_at": "2017-06-23T14:27:57.805Z",
                "name": "Riki",
                "email": "kdfhskjhdf"
            }
        ],
        "trip": {
            "id": "67944e41-94b8-4771-81d5-0ef166e98858",
            "created_at": "2017-06-21T19:47:07.923Z",
            "updated_at": "2017-06-21T19:47:07.923Z",
            "code": "294820",
            "creator": {
                "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "created_at": "2017-06-20T19:12:30.744Z",
                "updated_at": "2017-06-20T19:12:30.744Z",
                "name": "Riki Konikoff"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 Main St",
            "destination_latitude": "1.37345",
            "destination_longitude": "2.284735",
            "name": "My Trip",
            "invite_code": {
                "id": "c0a391ce-c8b7-4cd9-bb71-0e6be50b2e34",
                "code": "294820"
            }
        },
        "locations": []
    }
}
```