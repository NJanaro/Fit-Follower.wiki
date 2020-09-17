### Users

| Column Name     | Data Type |                   Details |
|-----------------|:---------:|--------------------------:|
| id              |  integer  |     not null, primary key |
| username        |   string  | not null, indexed, unique |
| email           |   string  | not null, indexed, unique |
| password_digest | string    |                  not null |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  |                  not null |
| updated_at      | datetime  |                  not null |

### Routes

| Column Name | Data Type |               Details |
|-------------|:---------:|----------------------:|
| id          |  integer  | not null, primary key |
| user_id     |  integer  | not null, foreign key |
| route name  |   string  |      not null, unique |
| created_at  | integer   |              not null |
| updated_at  | integer   |             not null  |
| description | string    |             optional  | 
| activity    | string    |             optional  | 
| distance    | integer   |             optional  | 
  
### Workouts

| Column Name   | Data Type |               Details |
|---------------|:---------:|----------------------:|
| id            |  integer  | not null, primary key |
| user_id       |  integer  | not null, foreign key |
| duration      |  integer  |              not null |
| distance      |  integer  |              not null |
| average speed |  integer  |              not null |
| workout name  |  string   |              optional | 
| route_id      |  integer  |  optional, foreign key|
  