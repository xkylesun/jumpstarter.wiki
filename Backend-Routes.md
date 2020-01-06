# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns the user information

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### projects
* `GET /api/projects` - returns the newest 12 projects
* `GET /api/projects/:id` - returns the project information
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project
