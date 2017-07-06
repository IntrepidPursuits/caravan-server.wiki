To remove a user from a car (but not its associated trip), use ```PATCH /cars/:car_id/leave```.

Requirements:
* User must be authenticated
* User must be signed up for both the trip and the car
* If user is the owner of the car, leaving it will also DELETE the car (and remove it from any other signups)

Sample Request:
```
PATCH /api/v1/cars/81a90702-5336-41b5-9beb-44d88107f7fa/leave HTTP/1.1
Host: localhost:3000
Accept: application/vnd.caravan-server.com; version=1
Content-Type: application/json
Authorization: Bearer eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJiOT...
Cache-Control: no-cache
Postman-Token: d44e2f43-def3-e932-abe4-09346e8c3da9
```
Sample Response
```
204 No Content
```