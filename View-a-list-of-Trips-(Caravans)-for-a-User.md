# GET /api/v1/users/:user_id/trips

Requirements:
* The user must be authenticated
* Users may only view their own trips
***

Example Request:
```
GET /api/v1/users/f417e7e2-c72c-4d69-9984-1a36ea64f4f3/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiO...
Cache-Control: no-cache
Postman-Token: b300345c-726e-9bc5-f6f5-269df0b40aaf
```

Example Response:
```
200 OK
```
```
{
    "trips": [
        {
            "id": "6ebf7a47-1c96-4376-94a7-d78525b8bfe6",
            "created_at": "2017-06-27T19:15:00.387Z",
            "updated_at": "2017-06-27T19:15:00.387Z",
            "code": "050920",
            "departing_on": "2017-06-27T00:00:00.000Z",
            "destination_address": "150 First St, Cambridge, MA",
            "destination_latitude": "42.3662828",
            "destination_longitude": "-71.0799079",
            "name": "Marjie's Test Trip"
        }
    ]
}
```