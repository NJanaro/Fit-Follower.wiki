## HTML

* ```GET /``` ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users``` - returns all the users for the search for friends feature
* ```GET /api/users/:id``` - returns all the users details and stats/ nested route to view friends that are followed possibly
* ```POST /api/users``` - standard sign up
### ```sessions```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out
### ```routes```
* ```GET /api/routes``` - returns all users created routes (user id comes from required logged in)
* ```GET /api/routes/:id``` - returns a single route with attached workouts if any 
* ```POST /api/routes``` - create a new route
* ```DELETE /api/routes/:id``` - delete a route (will require user_id match of current user)
### ```workouts```
* ```GET /api/workouts/:id``` - returns a specific workout
* ```GET /api/workouts``` - returns all the workouts completed by a user
* ```POST /api/workouts``` - creates a new workout
* ```DELETE /api/workouts/:id``` - deletes a workout
* ```PATCH /api/workouts/:id``` - edits a workout

