# GET api/v1/trips/:id

Requirements:
* The user must be authenticated


Example request: 
```
GET /api/v1/trips/e855af21-ea03-4bc0-8d6d-d034cff25eb5 HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDA4MzU3NDV9.K3-qto4hrCm9OIXO7NFHDrTYjIVol7DGB-O0Q93naKc
Cache-Control: no-cache
Postman-Token: 165e029e-5a3f-58d8-20f8-abd2a368671a

```

Example response: 
```
200 OK
```
```
{
    "trip": {
        "id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
        "created_at": "2017-06-21T16:29:22.709Z",
        "updated_at": "2017-06-21T16:29:22.709Z",
        "cars": [
            {
                "id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "created_at": "2017-06-21T16:29:29.802Z",
                "updated_at": "2017-06-21T16:29:29.802Z",
                "max_seats": 1,
                "name": "Tweety",
                "status": "not_started"
            },
            {
                "id": "32b2296b-6d69-4a49-9aa7-43e00feeb6bd",
                "created_at": "2017-06-21T16:29:35.830Z",
                "updated_at": "2017-06-21T16:29:35.830Z",
                "max_seats": 1,
                "name": "Fun car",
                "status": "not_started"
            }
        ],
        "code": "62970a",
        "creator": {
            "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
            "created_at": "2017-06-21T16:28:55.476Z",
            "updated_at": "2017-06-21T16:28:55.476Z",
            "name": "Marjie Lam",
            "google_identity": {
                "id": "f7f8a19b-0e99-4f51-833d-0dcb410fea69",
                "email": "mlam@intrepid.io",
                "image": null,
                "provider": "google",
                "uid": "12ljw4234rk3",
                "user_id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "created_at": "2017-06-21T18:39:49.524Z",
                "updated_at": "2017-06-21T18:39:49.524Z"
            }
        },
        "departing_on": "-4712-01-01T00:00:00.000Z",
        "destination_address": "123 sesame st",
        "destination_latitude": "1.233235",
        "destination_longitude": "3.453453",
        "name": "Ski Trip",
        "signed_up_users": [
            {
                "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "name": "Marjie Lam",
                "created_at": "2017-06-21T16:28:55.476Z",
                "updated_at": "2017-06-21T16:28:55.476Z"
            },
            {
                "id": "5836e07a-9c08-476b-9719-59a178ca032d",
                "name": "Riki Konikoff",
                "created_at": "2017-06-21T16:29:00.611Z",
                "updated_at": "2017-06-21T16:29:00.611Z"
            },
            {
                "id": "eb1a1160-3b42-47dc-bfb9-3f44b4fafffe",
                "name": "Ricky Chen",
                "created_at": "2017-06-21T16:29:06.139Z",
                "updated_at": "2017-06-21T16:29:06.139Z"
            }
        ]
    }
}
```