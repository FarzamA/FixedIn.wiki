# HTML 
* `GET /` `StaticPagesController#root`

# API Endpoints
### `users`
* `GET /api/users/:id` - Fetch user information for profile page, post, or comment
* `POST /api/users` - Create a new user after signup
* `PATCH /api/user` - Update to user profile 
* `DELETE /api/users` - Remove user account unless demo user

### `experience`
* `GET /api/experience` - Fetch experience information for user
* `POST /api/experience` - Add experience
* `PATCH /api/experience/:experience_id` - Edit experience
* `DELETE /api/experience/:id` - Remove experience

### `education`
* `GET /api/education` - Fetch education information for user
* `POST /api/education` - Add education
* `PATCH /api/education/:education_id` - Edit education
* `DELETE /api/education/:id` - Remove education

### `connections` 
* `GET /api/users/:id/connections` - Fetch user connections
* `POST /api/users/:id/connections/:connection_id` - Create connection
* `DELETE /api/users/:id/connections/:connection_id` - Remove connection

### `posts`
* `GET /api/posts` - Fetch current user posts
* `POST /api/user/:id/posts` - Create post
* `PATCH /api/posts/:id` - Edit post
* `DELETE /api/posts/:id` - Remove post

### `comments`
* `GET /api/posts/:id/comments` - Fetches all comments on a post
* `POST /api/posts/:id/comments` - Create a new comment
* `PATCH /api/posts/:id/comments/:comments_id` - Edit a comment
* `DELETE /api/comments/:id` - Remove comment

### `likes`
* `POST /api/posts/:id/likes` - Like a post
* `DELETE /api/likes/id` - Unlike a post


