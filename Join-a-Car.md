You join a car in a trip with ```PATCH /cars/:car_id/join```. You will pass in an access token and a car id, and the server will add the current User to the Car by adding the Car's id to the relevant Signup.

Requirements:
* Authorized user
* User is already signed up for the car's trip (there is already a Signup tying the user to the trip)
* The car is not yet full (car.users.count < car.max_seats)

Notes:
* If the current user is already signed up for a car in this trip, you can still submit a request to this endpoint
  * If they are signed up for a different car than the one they pass in, it will move them from one car to the next, unless they own the car they are already signed up for. If they own a different car in the trip, they must delete it before signing up for a different one.
  * If they are already signed up for the exact car they are trying to join, nothing will happen. No error but also no action.
***
Sample Request:
```
PATCH /api/v1/cars/dd35c7ba-9a8b-4562-8c1d-38d3af01a507/join HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI4OGIyNDcyOC0zYWRmLTRjNGMtYmY0MS1kOWMwOGJjNjBkMWUiLCJleHAiOjE1MDI2NDI1NjR9.uii8fW8SX0TntCgxscgNFM1kOPnKnr5PuLDDUqxD_dU
```

Sample Response:
```
200 OK
```
```
{
    "car": {
        "id": "dd35c7ba-9a8b-4562-8c1d-38d3af01a507",
        "created_at": "2017-07-13T14:20:23.352Z",
        "updated_at": "2017-07-13T14:27:21.706Z",
        "max_seats": 5,
        "name": "Marjie's Car",
        "owner_id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
        "passengers": [
            {
                "id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
                "created_at": "2017-06-22T14:47:24.347Z",
                "updated_at": "2017-06-22T14:47:24.347Z",
                "name": "Caravan Test",
                "email": "get.in.da.caravan@gmail.com",
                "image": "https://lh6.googleusercontent.com/-MOWYGqyvPSE/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXyeGk5YEJMVe1C_nhPpccvkj_-5qg/s96-c/photo.jpg"
            },
            {
                "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
                "created_at": "2017-06-27T18:38:39.941Z",
                "updated_at": "2017-07-13T15:32:37.359Z",
                "name": "Marjie's Evil Twin",
                "email": "example@example.com",
                "image": null
            },
            {
                "id": "88b24728-3adf-4c4c-bf41-d9c08bc60d1e",
                "created_at": "2017-07-05T21:15:48.090Z",
                "updated_at": "2017-07-13T19:32:06.717Z",
                "name": "Riki's Super Evil Twin",
                "email": "rikieviltwin@intrepid.io",
                "image": null
            }
        ],
        "seats_remaining": 2,
        "status": "in_transit",
        "trip": {
            "id": "b23726dd-5f43-4e60-8d0c-3b04959e690c",
            "created_at": "2017-06-30T18:57:31.747Z",
            "updated_at": "2017-06-30T18:57:31.747Z",
            "code": "652422",
            "creator": {
                "id": "f417e7e2-c72c-4d69-9984-1a36ea64f4f3",
                "created_at": "2017-06-27T18:38:39.941Z",
                "updated_at": "2017-07-13T15:32:37.359Z",
                "name": "Marjie's Evil Twin"
            },
            "departing_on": "2017-06-29T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "42.3662828",
            "destination_longitude": "-71.0799079",
            "name": "Marjie's Other Test Trip"
        }
    }
}
```