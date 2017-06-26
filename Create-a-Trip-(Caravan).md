# POST api/v1/trips

NOTE: This will be valid once CAR-65 is merged.

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJlYWNkODVkMC1iMzgwLTQwNmItYTQ2Ny0yYzJhYWY5ODVmNzIiLCJleHAiOjE1MDEwOTM0NTF9.JuywpZpyYBMZtLORRpoLqwX0PtmxDrxezlZhOXZkZCM
Cache-Control: no-cache
Postman-Token: 202883e8-67ef-00be-ebe5-c901d088e20c

{ 
	"trip": {
		"creator_id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
		 "name": "Apprentice Party",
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
        "id": "7efb0218-2823-4704-a6c8-7d4a4a77f819",
        "created_at": "2017-06-26T18:26:16.005Z",
        "updated_at": "2017-06-26T18:26:16.005Z",
        "cars": [],
        "code": "724604",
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
        "name": "Apprentice Party",
        "signed_up_users": [
            {
                "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
                "name": "Marjie Lam",
                "created_at": "2017-06-21T16:28:55.476Z",
                "updated_at": "2017-06-21T16:28:55.476Z"
            }
        ]
    }
}
```