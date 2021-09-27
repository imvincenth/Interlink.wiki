## HTML
+ `GET` `/StaticPagesController#root`

<br />

## API Endpoints
### `Users`
+ `GET` `/api/users` returning user information for the search feature
+ `GET` `/api/users/:id` return a single user's profile
+ `POST` `/api/users` creating new users, user sign up
+ `PATCH` `/api/users/:id` editing user information (first, last name, email)
+ `DELETE` `/api/users/:id` removing a user account

### `Session`
+ `POST` `/api/session` login
+ `DELETE` `/api/session` logout

### `Posts`
+ `GET` `/api/posts` fetching all posts used for the main feed
+ `POST` `/api/posts` creating a new post
+ `PATCH` `/api/posts/:id` editing an existing post belonging to the user
+ `DELETE` `/api/posts/:id` deleting an existing post belonging to the user

### `Comments`
+ `GET` `/api/comments` 
+ `POST` `/api/comments` 
+ `PATCH` `/api/comments/:id` 
+ `DELETE` `/api/comments/:id` 

### `Reactions`
+ `POST` `/api/reactions`
+ `PATCH` `/api/reactions/:id`
+ `DELETE` `/api/reactions/:id`

### `Connections`
+ `GET` `/api/connections`
+ `POST` `/api/connections`
+ `PATCH` `/api/connections/:id`
+ `DELETE` `/api/connections/:id`

### `Education`
+ `GET` `/api/education`
+ `POST` `/api/education`
+ `PATCH` `/api/education/:id`
+ `DELETE` `/api/education/:id`

### `Experience`
+ `GET` `/api/experiences`
+ `POST` `/api/experiences`
+ `PATCH` `/api/experiences/:id`
+ `DELETE` `/api/experiences/:id`