# POST /api/v1/auths

A request to ```POST /auths``` will log a user in to the app. 

Requirements:
* User must have a valid google account (with name and profile picture).

Save the "access_token" from the response for access to the rest of the app. The other endpoints will all ask for this token as part of your request.
***

Sample Request
```
POST /api/v1/auths HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 67fb40c9-a327-2b0b-b958-2e9b79adc360

{
	"auth": {
		"token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImEwZfj42j4lk32j4lk3jlkhkjdshgkajdhkehjfkjehjk5h4kj5hkjdhfsakjh45Sj6rlA3G8NayWfTSUMu3ApP5MFpjUNkV9dC7y1gCTXTu4J24SiQTM6Y8fR_Cu2L9EYmW8lBCW_q5uZBFElGox8Cc_hATvcIOtK4mPfnw"
	}
}
```

Sample Response
```
201 Created
```
```
{
    "auth": {
        "access_token": "eyJ0eXAiOiJKkjarkljaekrj423jhajhkjh4po54u56rTbcTUwrWEkPnJHNYIqthhXmbnY",
        "user": {
            "id": "07861a0e-7dc3-4b12-9503-2a1a1d7ca9ef",
            "created_at": "2017-06-27T18:33:34.905Z",
            "updated_at": "2017-06-27T18:33:34.905Z",
            "name": "Marjie Lam",
            "google_identity": {
                "id": null,
                "email": null,
                "image": "https://lh5.googleusercontent.com/-kgrVmTpe7Uc/AAAAAAAAAAI/AAAAAAAAAAA/AI6yGXwaXGVfL8sO3eIlIR50_Ib_uJh6vg/s96-c/photo.jpg",
                "provider": "google",
                "uid": "109280999845926089830",
                "user_id": "07861a0e-7dc3-4b12-9503-2a1a1d7ca9ef",
                "created_at": null,
                "updated_at": null
            }
        }
    }
}
```

***
Sample bad request
```
POST /api/v1/auths HTTP/1.1
Host: caravan-server-staging.herokuapp.com
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: e1452d56-44fa-9c76-48c7-7c9e2a6f2549

{
	"auth": {
		"token": "badtoken"
	}
}
```
Sample bad response
```
{
    "errors": "Unauthorized Client ID"
}
```