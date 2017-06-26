# POST api/v1/trips

NOTE: In the future, we will automatically sign up the current user for that trip. See CAR-65.

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDA4MzU3NDV9.K3-qto4hrCm9OIXO7NFHDrTYjIVol7DGB-O0Q93naKc
Cache-Control: no-cache
Postman-Token: 9b0119b9-336f-77d6-583d-399d524112c0

{ 
	"trip": {
		 "name": "Intrepid BBQ",
		 "departing_on": "Thu, 01 Jan -4712 00:00:00 UTC +00:00",
		 "destination_address": "150 First St, Cambridge, MA",
		 "destination_latitude": "123.2341",
		 "destination_longitude": "345.2344"
	}	
}
```

Example response:
```
{
    "trip": {
        "id": "39a3f78d-8583-42ca-bf98-3a0c5781b9cd",
        "created_at": "2017-06-23T18:49:42.256Z",
        "updated_at": "2017-06-23T18:49:42.256Z",
        "cars": [],
        "code": "191450",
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
        "destination_address": "150 First St, Cambridge, MA",
        "destination_latitude": "123.2341",
        "destination_longitude": "345.2344",
        "name": "Intrepid BBQ",
        "signed_up_users": [],
        "invite_code": {
            "id": "21d234cd-f2a2-420a-85c7-07a76bd687f1",
            "code": "191450"
        },
        "signups": [],
        "users": []
    }
}
```