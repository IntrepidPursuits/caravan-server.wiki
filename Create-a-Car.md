# POST api/v1/cars

Requirements:
* The user must be authenticated
* User must be signed up for the car's trip
* There cannot be multiple cars with the same name in the same trip
* If the user already "owns" a car on this trip, a request to this endpoint will fail.

Example Request:
```
POST /api/v1/cars HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJkM2Mw...
Cache-Control: no-cache
Postman-Token: e54a45dc-04a9-909d-8c6c-1ce317ed5f99

{
	"car": {
		"trip_id": "332fc36f-a843-4f75-acda-3236f04b02b1",
		"max_seats": 1,
		"name": "Something Amazing, I guess"
	}
}
```

Example Response:
```
201 Created
```
```
{
    "car": {
        "id": "f5dcfe43-d081-4d02-b940-99d75845e565",
        "created_at": "2017-06-30T17:02:52.417Z",
        "updated_at": "2017-06-30T17:02:52.417Z",
        "max_seats": 1,
        "name": "Something Amazing, I guess",
        "status": "not_started",
        "passengers": [
            {
                "id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b",
                "created_at": "2017-06-21T19:26:39.798Z",
                "updated_at": "2017-06-21T19:26:39.798Z",
                "name": "Jenny Shalai",
                "email": "jshalai@intrepid.io"
            }
        ],
        "trip": {
            "id": "332fc36f-a843-4f75-acda-3236f04b02b1",
            "created_at": "2017-06-30T16:59:48.644Z",
            "updated_at": "2017-06-30T16:59:48.644Z",
            "code": "167209",
            "creator": {
                "id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b",
                "created_at": "2017-06-21T19:26:39.798Z",
                "updated_at": "2017-06-21T19:26:39.798Z",
                "name": "Jenny Shalai"
            },
            "departing_on": "2017-06-30T00:00:00.000Z",
            "destination_address": "153 Chiswick Rd, Boston, MA 02135",
            "destination_latitude": "42.341293",
            "destination_longitude": "-71.154441",
            "name": "A Really Awesome Adventure"
        },
        "locations": []
    }
}
```