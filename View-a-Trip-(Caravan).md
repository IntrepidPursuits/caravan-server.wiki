# GET api/v1/trips/:id

Requirements:
* The user must be authenticated


Example request: 
```
GET /api/v1/trips/29377937-d93b-46ea-92f7-435ff05ce6b1 HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlMGI5ZGEzMi0zZmQ1LTQyY2YtYjBkMC00MzNiZDk2NjZjZjAiLCJleHAiOjE1MDIzNzQ5MTB9.8-xDDzXnkDw9W0ysiSLwDv3yfOFEjd2dl5WQu-QB5l8
Cache-Control: no-cache
Postman-Token: 3aa4c7b6-ed5c-ac2a-e631-d6c967b81fd6
```

Example response: 
```
200 OK
```
```
{
    "trip": {
        "id": "29377937-d93b-46ea-92f7-435ff05ce6b1",
        "created_at": "2017-07-05T19:31:01.251Z",
        "updated_at": "2017-07-05T19:31:01.251Z",
        "cars": [
            {
                "id": "0daae1c1-7865-4f81-b599-8825f57c7e0c",
                "created_at": "2017-07-10T14:43:54.804Z",
                "updated_at": "2017-07-10T14:43:54.804Z",
                "max_seats": 1,
                "name": "Test Name",
                "owner_id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
                "passengers": [
                    {
                        "id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
                        "created_at": "2017-06-22T14:47:24.347Z",
                        "updated_at": "2017-06-22T14:47:24.347Z",
                        "name": "Caravan Test",
                        "email": "get.in.da.caravan@gmail.com",
                        "image": "https://lh6.googleusercontent.com/-MOWYGqyvPSE/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXyeGk5YEJMVe1C_nhPpccvkj_-5qg/s96-c/photo.jpg"
                    }
                ],
                "status": "not_started",
                "signups": [
                    {
                        "id": "9e2c104d-86fc-4b05-aca6-6c897defffbb",
                        "created_at": "2017-07-05T19:31:01.262Z",
                        "updated_at": "2017-07-10T14:43:54.840Z",
                        "trip_id": "29377937-d93b-46ea-92f7-435ff05ce6b1",
                        "user_id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
                        "car_id": "0daae1c1-7865-4f81-b599-8825f57c7e0c"
                    }
                ]
            }
        ],
        "code": "411451",
        "creator": {
            "id": "e0b9da32-3fd5-42cf-b0d0-433bd9666cf0",
            "created_at": "2017-06-22T14:47:24.347Z",
            "updated_at": "2017-06-22T14:47:24.347Z",
            "name": "Caravan Test"
        },
        "departing_on": "2017-07-05T00:00:00.000Z",
        "destination_address": "Maui, Hawaii, USA",
        "destination_latitude": "20.798362600000004",
        "destination_longitude": "-156.3319253",
        "name": "Maui"
    }
}
```