# POST api/v1/trips

NOTE: Soon, users will automatically be signed up when they create a trip, so the creator will be listed in the list of signed up users in the response.

Requirements:
* The user must be authenticated
* Trip name must be unique

Example request:
```
POST /api/v1/trips HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJkM...
Cache-Control: no-cache
Postman-Token: fdb0898b-e890-4b90-0c41-8f216e105e7c

{
	"trip": {
		"name": "A Really Awesome Adventure",
		"departing_on": "Fri, 30 Jun 2017",
		"destination_address": "153 Chiswick Rd, Boston, MA 02135",
		"destination_latitude": 42.341293,
		"destination_longitude": -71.154441
	}
}
```

Example response:
```
201 Created
```

```
{
    "trip": {
        "id": "332fc36f-a843-4f75-acda-3236f04b02b1",
        "created_at": "2017-06-30T16:59:48.644Z",
        "updated_at": "2017-06-30T16:59:48.644Z",
        "cars": [],
        "code": "167209",
        "creator": {
            "id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b",
            "created_at": "2017-06-21T19:26:39.798Z",
            "updated_at": "2017-06-21T19:26:39.798Z",
            "name": "Jenny Shalai",
            "google_identity": {
                "id": "4f496740-8cb3-4ecb-991a-4acba601e302",
                "email": "jshalai@intrepid.io",
                "image": "https://lh5.googleusercontent.com/-l...ChaGYTLE4A/s96-c/photo.jpg",
                "provider": "google",
                "uid": "1082077735..1",
                "user_id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b",
                "created_at": "2017-06-21T19:26:39.843Z",
                "updated_at": "2017-06-22T20:06:34.699Z"
            }
        },
        "departing_on": "2017-06-30T00:00:00.000Z",
        "destination_address": "153 Chiswick Rd, Boston, MA 02135",
        "destination_latitude": "42.341293",
        "destination_longitude": "-71.154441",
        "name": "A Really Awesome Adventure",
        "signed_up_users": [
            {
                "id": "d3c08a57-b9b3-4e16-8929-0f957ec2a30b",
                "name": "Jenny Shalai",
                "created_at": "2017-06-21T19:26:39.798Z",
                "updated_at": "2017-06-21T19:26:39.798Z"
            }
        ]
    }
}
```

Example Bad Response (when trying to create a trip with a name that has already been taken):
```
422 Unprocessable Entity
```

```
{
    "errors": "Validation failed: Name has already been taken"
}
```