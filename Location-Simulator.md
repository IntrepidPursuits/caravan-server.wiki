There are rake tasks you can use to simulate locations of two moving cars for the purpose of a demo. The ```car_ids``` are set as environment variables, as well as the access tokens for the car's owners (you need these in order to create locations for the cars). Be sure to update both if you want to demo different cars.

```rake location_simulator:reset_locations``` will reset the locations of the cars to be near the Intrepid offices.

```rake location_simulator:perform``` will starting updating the locations, with a pause as long as the ```SIMULATOR_SLEEP_INTERVAL``` environment variable is set for.