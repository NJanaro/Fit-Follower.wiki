## HTML

* ```GET /``` ```StaticPagesController#root```

## API Endpoints

### ```users```
* ```GET /api/users``` - returns all the users for the search for friends feature
* ```GET /api/users/:id``` - returns all the users details and stats/ nested route to view friends that are followed possibly
* ```POST /api/users``` - standard sign up
   ### ```routes```
   * ```GET /api/users/:id/routes``` - returns all users created routes (user id comes from required logged in)
   * ```GET /api/users/:userId/route/:routeId``` - returns a single route with attached workouts if any 
   * ```POST /api/users/:userId/routes``` - create a new route
   * ```DELETE /api/users/:userId/routes/:routeId``` - delete a route (will require user_id match of current user)
   ### ```workouts```
   * ```GET /api/users/:userId/workouts/:workoutId``` - returns a specific workout
   * ```GET /api/users/:userId/workouts``` - returns all the workouts completed by a user
   * ```POST /api/users/:userId/workouts``` - creates a new workout
   * ```DELETE /api/users/:userId/workouts/:id``` - deletes a workout
   * ```PATCH /api/users/:userId/workouts/:id``` - edits a workout
### ```sessions```
* ```POST /api/session``` - log in
* ```DELETE /api/session``` - log out


