# POST /trips

NOTE: In the future, we will require authentication, and we will use the current user as the creator instead of expecting the creator_id to be passed in. We will also automatically sign up the current user for that trip.

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 85ba3fef-7d02-309d-2ff7-cc7856c9e388

{ 
	"trip": {
		"creator_id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
		 "name": "African Safari",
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
        "cars": [],
        "code": "b9cb04",
        "created_at": "2017-06-21T16:56:28.541Z",
        "creator": {
            "id": "eacd85d0-b380-406b-a467-2c2aaf985f72",
            "name": "Marjie Lam",
            "google_identity": null
        },
        "departing_on": "-4712-01-01T00:00:00.000Z",
        "destination_address": "150 First St, Cambridge, MA",
        "destination_latitude": "123.2341",
        "destination_longitude": "345.2344",
        "id": "c6664c89-d380-45e9-9d39-60c263834b3a",
        "name": "African Safari",
        "signed_up_users": [],
        "updated_at": "2017-06-21T16:56:28.541Z",
        "invite_code": {
            "id": "e85d3ded-b0a0-4f44-861c-e2f40f49cd1a",
            "code": "b9cb04"
        },
        "signups": [],
        "users": []
    }
}
```