## Components file tree:
* Root
  * App
    * NavBar
    * Main page
   
## Routes, defined in APP, will render the following components
* ```/```: Splash
* ```/login```: SessionForm
* ```/signup```: UserForm
* ```/dashboard```: 
  * FeedIndex
  * SideBarStats
* ```/users/:id```:
  * UserShow 
    * UserContainter (maps the users stats with a selector maybe and some images urls to put on a carousel)
* ```/users/:id/routes```: 
  *UsersRoutesShow (nested route)
* ```/routes/new```: RouteForm (CreateRouteContainer)
* ```/routes/id```: 
  * RouteForm (EditRouteContainer)
  * RouteShow
* ```/workouts```:
  * WorkoutsIndex (shows logged in users workouts)
  * WorkoutsForm (NewWorkoutsContainer)
* ```/workouts/:id```:
  * WorkoutsShow
  * WorkoutsForm (EditWorkoutsContainer)


