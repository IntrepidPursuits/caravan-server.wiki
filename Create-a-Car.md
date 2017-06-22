Sample request
```
POST /api/v1/cars HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: eb8a3f54-5c62-7088-feb4-0d3c89981790

{
	"car": {
		"trip_id": "ca7359b6-2b3f-4d00-b365-08ca4612a946",
		"max_seats": 1,
                "name": "My Cool Car",
		"status": 0
	}
}
```
Sample response
```
{
    "car": {
        "id": "f2259b8e-d7e6-4fec-ac86-92d0edfe7b09",
        "max_seats": 1,
        "name": "My Cool Car",
        "status": "not_started",
        "trip": {
            "created_at": "2017-06-19T14:45:10.954Z",
            "creator": {
                "id": "96cb3fa9-7ea3-4ef5-8ad9-4ff29b910afa",
                "name": "Riki",
                "created_at": "2017-06-19T14:42:51.426Z",
                "updated_at": "2017-06-19T14:42:51.426Z"
            },
            "departing_on": "-4712-01-01T00:00:00.000Z",
            "destination_address": "123 Sesame St",
            "destination_latitude": "1.24464",
            "destination_longitude": "2.6938249",
            "id": "ca7359b6-2b3f-4d00-b365-08ca4612a946",
            "invite_code": "294846",
            "name": "Fun trip!",
            "signed_up_users": [],
            "updated_at": "2017-06-19T14:45:10.954Z"
        },
        "passengers": [],
        "locations": []
    }
}
```

***
Sample bad request:
```
POST /api/v1/cars HTTP/1.1
Host: localhost:3000
params: { car: {} }.to_json
headers: application/vnd.caravan-server.com; version=1
Cache-Control: no-cache
Postman-Token: 7645d4a5-f02f-6fd0-5a6b-13e940037ae5
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxkTrZu0gW
```
Sample bad response
```
{
    "status": 400,
    "error": "Bad Request",
    "exception": "#<ActionController::ParameterMissing: param is missing or the value is empty: car>",
    "traces": {...}
}
```