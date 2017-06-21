# GET /trips/:id

NOTE: In the future, we will require authentication in order to see details of a trip. 

Example request: 
```
GET /api/v1/trips/e855af21-ea03-4bc0-8d6d-d034cff25eb5 HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: e5b2f9ea-f607-2d03-42f5-f306f5020e25
```

Example response: 
```
{
    "trip": {
        "cars": [
            {
                "id": "9eb1ff9d-5b12-4714-a0c0-53fa88fe2d30",
                "trip_id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
                "max_seats": 1,
                "status": "not_started",
                "created_at": "2017-06-21T16:29:29.802Z",
                "updated_at": "2017-06-21T16:29:29.802Z",
                "name": "Tweety"
            },
            {
                "id": "32b2296b-6d69-4a49-9aa7-43e00feeb6bd",
                "trip_id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
                "max_seats": 1,
                "status": "not_started",
                "created_at": "2017-06-21T16:29:35.830Z",
                "updated_at": "2017-06-21T16:29:35.830Z",
                "name": "Fun car"
            }
        ],
        "code": "62970a",
        "created_at": "2017-06-21T16:29:22.709Z",
        "creator": {
            "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
            "name": "Marjie Lam",
            "google_identity": null
        },
        "departing_on": "-4712-01-01T00:00:00.000Z",
        "destination_address": "123 sesame st",
        "destination_latitude": "1.233235",
        "destination_longitude": "3.453453",
        "id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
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
        ],
        "updated_at": "2017-06-21T16:29:22.709Z"
    }
}
```