A request to ```POST /auths``` will log a user in to the app. 

Requirements:
* User must have a valid google account (with name and profile picture).


Save the "access_token" from the response for access to the rest of the app. The other endpoints will all ask for this token as part of your request.
***

Sample Request
```
POST /api/v1/auths HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 7b48c23c-b397-b101-a99e-1c4c9610776d

{
	"auth": {
		"token": "eyJhbGciOiJSUzI1NiIsImtpZCI6ImRiNjc3YmJkYWU4YWI0ZTc5MmY3MTQyMDRiNGVlNGJhMmUwYmVjYjMifQ.eyJhenAiOiI0MjcwMjg4MTg0ODAtMTFhbzh0bDhsNzU4NWVjcmlvb3E2dmRhM2UwcHJqZ2EuYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJhdWQiOiI0MjcwMjg4MTg0ODAtMTFhbzh0bDhsNzU4NWVjcmlvb3E2dmRhM2UwcHJqZ2EuYXBwcy5nb29nbGV1c2VyY29udGVudC5jb20iLCJzdWIiOiIxMTgwNDE2MjgyNDI4NjYwNDAzMDgiLCJoZCI6ImludHJlcGlkLmlvIiwiZW1haWwiOiJya29uaWtvZmZAaW50cmVwaWQuaW8iLCJlbWFpbF92ZXJpZmllZCI6dHJ1ZSwiYXRfaGFzaCI6IjVwNkZsWW1ENG5TYWEwNDdpdFdXMUEiLCJpc3MiOiJhY2NvdW50cy5nb29nbGUuY29tIiwiaWF0IjoxNDk3OTg1OTM5LCJleHAiOjE0OTc5ODk1MzksIm5hbWUiOiJSaWtpIEtvbmlrb2ZmIiwicGljdHVyZSI6Imh0dHBzOi8vbGg0Lmdvb2dsZXVzZXJjb250ZW50LmNvbS8tMktHUWF1QjllemcvQUFBQUFBQUFBQUkvQUFBQUFBQUFBQXMvOTJGNzktbzF6RkEvczk2LWMvcGhvdG8uanBnIiwiZ2l2ZW5fbmFtZSI6IlJpa2kiLCJmYW1pbHlfbmFtZSI6Iktvbmlrb2ZmIiwibG9jYWxlIjoiZW4ifQ.Di5RgbrYL7f3OzQo7jNWiaH97pAez12hQD8UBFZPajyVDWWZ2KIUuA1Y8-4-HQp11vquej9CjZukDLoQCv9iIKANP9WgnWxjDhy9FOXI60pJz_AAOev3DY4i7lRsOmYmXVz_nnfapmQG7MLBwzRGW1Fg-9jjHII_CJhIH_alJ-dNtWSrFcGBAWX7DVwg8D6kwL4oFppYO9LQ8MMIR8GT9XalniFZNqlOEbQ4I-VPVsnmFXCb07KqWy8xkEqY2ntDp0JHqyf-lr8wML8JpJte9aTD56zj0EBx0wuL84xkQDXQmG1P54DfcimH5Hg806DJtf5Nff_soYLjd93EvGABkA"
	}
}
```

Sample Response
```
{
    "auth": {
        "access_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiIwNWM1NDFjOS04NDFiLTQxNTItODVjNi04MmNmNjBjYTVlOTIiLCJleHAiOjE1MDA1Nzc5NTB9.DQYBfNKNWtdC4efdfHEBPOfQKG91GiLtUW9-9GHvagg",
        "user": {
            "id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
            "name": "Riki Konikoff",
            "google_identity": {
                "id": "c20d1ec9-0a1a-4688-a602-dacb4dde58ed",
                "email": "rkonikoff@intrepid.io",
                "image": "https://a_photo.jpg",
                "provider": "google",
                "uid": "029438462839",
                "user_id": "05c541c9-841b-4152-85c6-82cf60ca5e92",
                "created_at": "2017-06-20T19:12:30.763Z",
                "updated_at": "2017-06-20T19:12:30.763Z"
            }
        }
    }
}
```

***
Sample bad request
```
POST /api/v1/auths HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Cache-Control: no-cache
Postman-Token: 4c11f41b-ff6b-4d12-80f0-cb6ae58a0e7e

{
	"auth": {
		"token": "not a good token"
	}
}
```
Sample bad response
```
{
    "status": 500,
    "error": "Internal Server Error",
    "exception": "#<Api::V1::ApiController::UnauthorizedAccess: Api::V1::ApiController::UnauthorizedAccess>",
    "traces": ...
}
```