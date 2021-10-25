# Backend Routes
## HTML 
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users/:id` - Fetch user information for profile page, post, or comment
* `POST /api/users` - Create a new user after signup
* `PATCH /api/user` - Update to user profile 
* `DELETE /api/users` - Remove user account unless demo user
### `connections` 
* `GET /api/users/:id/connections` - Fetch user connections
* `POST /api/users/:id/connections/:connection_id` - Create connection
* `DELETE /api/users/:id/connections/:connection_id` - Remove connection
