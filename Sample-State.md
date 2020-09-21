```
{
entities: {  
    user: {  
     1: {  
       id: 1,
       username: FunnyFastFella,
       imgUrl: https://www.google.com/url?sa=i&url=https%3A%2F%2Ftenor.com%2Fsearch%2Fim-here-gifs&psig=AOvVaw3KBAAbw0-W_wkSwNwZT5tb&ust=1600213670509000&source=images&cd=vfe&ved=0CAIQjRxqFwoTCLix8czq6esCFQAAAAAdAAAAABAD, 
       workouts: [1, 2],
       routes: []
     },
     2: {
       id: 2,
       username: BurgerAndFrys,
       imgUrl: https://media0.giphy.com/media/5zbMgry8oQsvIaC0sU/200.gif, 
       workouts: [3, 4, 5, 6, 7, 8],
       routes: [1, 2]
     }
   },
   workouts: {
     1: {
       id: 1,
       userId: 1,
       workoutName: "Getting off the couch", 
       duration: integer,
       distance: integer,
       average speed: integer
     },
     2: {
       id: 2,
       userId: 2,
       workoutName: "Feeling the wind in my hair", 
       duration: integer,
       distance: integer,
       average speed: integer,
       routeId: integer, foreign key (belongs to relationship is optional)
     },  
   routes: {
     1: {
       id: 1,
       userId: 2,
       routeName: "One of my many routes", 
       activity: "biking",
       description: "I thought of not putting a description here" (optional),
       distance: 21.5 miles,
       workoutId: [1, 2] (has many relationship is optional)
     }
   }
 },
 ui: {
     modal: sign-up,
     loading: true/false,
     infinite scroll: (bonus social media share of self and friends workouts)
   },
 errors: {
     createAccount: ["missing required field/password too short/must be valid email"]
     login: ["Incorrect username/password"],
   },
 session: { currentUserId: 1 }
 }
```