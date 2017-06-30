# GET /api/v1/users/:user_id/trips

Requirements:
* The user must be authenticated
* Users may only view their own trips
***

Example Request:
```
GET /api/v1/users/eacd85d0-b380-406b-a467-2c2aaf985f72/trips HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDEwODE5MDB9.ETMJyn2Rl9ccX65W_xaZbu00IE9lfGCbyrCfSOKZ5Jo
Cache-Control: no-cache
Postman-Token: c5105532-a9f7-c3c3-4c94-bcac1b4f52e3
```

Example Response:
```
200 OK
```
```
{
    "trips": [
        {
            "id": "e855af21-ea03-4bc0-8d6d-d034cff25eb5",
            "created_at": "2017-06-21T16:29:22.709Z",
            "updated_at": "2017-06-21T16:29:22.709Z",
            "code": "62970a",
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 sesame st",
            "destination_latitude": "1.233235",
            "destination_longitude": "3.453453",
            "name": "Ski Trip"
        },
        {
            "id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
            "created_at": "2017-06-23T18:49:42.256Z",
            "updated_at": "2017-06-23T18:49:42.256Z",
            "code": "191450",
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "123.2341",
            "destination_longitude": "345.2344",
            "name": "Intrepid BBQ"
        }
    ]
}
```