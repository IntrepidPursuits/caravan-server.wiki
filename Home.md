Welcome to the caravan-server wiki!

Staging url: https://caravan-server-staging.herokuapp.com

ER Diagram: https://github.com/IntrepidPursuits/caravan-server/wiki/ERD

Authorization Endpoint:
* [Login with Google: ```POST /api/v1/auths```](https://github.com/IntrepidPursuits/caravan-server/wiki/Log-In-with-Google)

Caravan Endpoints: 
* [Create:  ```POST /api/v1/trips```](https://github.com/IntrepidPursuits/caravan-server/wiki/Create-a-Trip-(Caravan))
* [Show: ```GET /api/v1/trips/:id```](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-Trip-(Caravan))  
* [Index: ```GET /api/users/:user_id/trips```](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-list-of-Trips-(Caravans)-for-a-User) 
* [Join a Caravan: ```POST /api/v1/signups```](https://github.com/IntrepidPursuits/caravan-server/wiki/Sign-up-for-a-Trip-(Caravan))

Car Endpoints:
* [Create: ```POST /api/v1/cars```](https://github.com/IntrepidPursuits/caravan-server/wiki/Create-a-Car) 
* [Show: ```GET /api/v1/cars/:id```](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-Car) 
* [Join a Car: ```PATCH /api/v1/signups/:id```](https://github.com/IntrepidPursuits/caravan-server/wiki/Join-a-Car) 
* [Leave a Car: ```PATCH /api/v1/signups/:signup_id/leave```](https://github.com/IntrepidPursuits/caravan-server/wiki/Leave-a-Car)

Status-Related Endpoints:
* [Start a Trip: ```PATCH /api/v1/cars/:car_id/status```](https://github.com/IntrepidPursuits/caravan-server/wiki/Start-a-Trip-(update-your-car's-status))
* [Add a Location: ```POST /api/v1/cars/:car_id/locations```](https://github.com/IntrepidPursuits/caravan-server/wiki/Add-a-Location)
* [View Locations of all the Cars in the Caravan: ```GET api/v1/trips/:trip_id/locations```](https://github.com/IntrepidPursuits/caravan-server/wiki/View-Locations-for-a-Trip-(Caravan))
* [End a Trip: ```PATCH /api/v1/cars/:car_id/status```](https://github.com/IntrepidPursuits/caravan-server/wiki/End-a-Trip-(update-your-car's-status))
