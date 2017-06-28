Welcome to the caravan-server wiki!

Staging url: https://caravan-server-staging.herokuapp.com

ER Diagram: https://github.com/IntrepidPursuits/caravan-server/wiki/ERD

Authorization Endpoint:
* [Login with Google](https://github.com/IntrepidPursuits/caravan-server/wiki/Log-In-with-Google) ````POST /api/v1/auths```

Caravan Endpoints: 
* [Create](https://github.com/IntrepidPursuits/caravan-server/wiki/Create-a-Trip-(Caravan)) ```POST /api/v1/trips```
* [Show](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-Trip-(Caravan))  ```GET /api/v1/trips/:id``` 
* [Index](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-list-of-Trips-(Caravans)-for-a-User) ```GET /api/users/:user_id/trips``` 
* Join a Caravan  -to be created shortly- ```POST /api/v1/signups```

Car Endpoints:
* [Create](https://github.com/IntrepidPursuits/caravan-server/wiki/Create-a-Car) ```POST /api/v1/cars``` 
* [Show](https://github.com/IntrepidPursuits/caravan-server/wiki/View-a-Car) ```GET /api/v1/cars/:id``` 
* [Join a Car](https://github.com/IntrepidPursuits/caravan-server/wiki/Join-a-Car) ```PATCH /api/v1/signups/:id``` 

Status-Related Endpoints:
* Start a Trip: ```PATCH /api/v1/cars/:car_id/status``` https://github.com/IntrepidPursuits/caravan-server/wiki/Start-a-Trip-(update-your-car's-status)
* End a Trip: ```PATCH /api/v1/cars/:car_id/status``` https://github.com/IntrepidPursuits/caravan-server/wiki/End-a-Trip-(update-your-car's-status)
* Add a Location: ```POST /api/v1/cars/:car_id/locations``` https://github.com/IntrepidPursuits/caravan-server/wiki/Add-a-Location
* View Locations of all the Cars in the Caravan: ```GET api/v1/trips/:trip_id/locations``` https://github.com/IntrepidPursuits/caravan-server/wiki/View-Locations-for-a-Trip-(Caravan)
