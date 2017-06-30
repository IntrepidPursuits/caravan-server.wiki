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
PATCH /api/v1/signups/48a56a9c-3041-4392-878f-02a2898ac936 HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwZDh...
Cache-Control: no-cache
Postman-Token: 51d89009-627c-ab6c-3fa8-e1033fa5ab08

{
	"signup": {
		"trip_id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
		"car_id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785"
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
        "id": "e0fedfcf-b397-4abc-b24e-1acb9ce4b785",
        "created_at": "2017-06-27T21:04:04.928Z",
        "updated_at": "2017-06-27T21:04:04.928Z",
        "max_seats": 1,
        "name": "Tweety",
        "status": "not_started",
        "passengers": [
            {
                "id": "0d8b89ee-befb-4b7d-8b16-174e1e76540a",
                "created_at": "2017-06-27T01:36:47.770Z",
                "updated_at": "2017-06-27T01:36:47.770Z",
                "name": "Steve Galbraith",
                "email": "galbernator@gmail.com"
            }
        ],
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
            "name": "Marjie's Test Trip",
            "invite_code": {
                "id": "fb60dfe1-d614-4af7-a3e1-eb214d81b5e5",
                "code": "050920"
            }
        },
        "locations": []
    }
}
```