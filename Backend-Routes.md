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
+ `GET` `/api/comments` fetching all comments relevant to a single post
+ `POST` `/api/comments` creating a new comment
+ `PATCH` `/api/comments/:id` editing an existing comment belonging to the user
+ `DELETE` `/api/comments/:id` deleting an existing comment belonging to the user 

### `Reactions`
+ `POST` `/api/reactions` adding a reaction to a post or comment
+ `PATCH` `/api/reactions/:id` changing the type of an existing reaction
+ `DELETE` `/api/reactions/:id` removing the reaction from a post or comment

### `Connections`
+ `GET` `/api/connections` fetching all of a user's connections
+ `POST` `/api/connections`  creating a new connection request
+ `PATCH` `/api/connections/:id` handling the status of a connection request
+ `DELETE` `/api/connections/:id` removing an existing connection

### `Education`
+ `GET` `/api/education` fetching the education information for a user
+ `POST` `/api/education` adding education information for a user
+ `PATCH` `/api/education/:id` editing the existing education for a user
+ `DELETE` `/api/education/:id` removing the education information from a user

### `Experience`
+ `GET` `/api/experiences` fetching the experience information for a user
+ `POST` `/api/experiences` adding a work experience for a user
+ `PATCH` `/api/experiences/:id` editing the exiting experience for a user
+ `DELETE` `/api/experiences/:id` remove the work experience from a user