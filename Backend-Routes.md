# Backend Routes
## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `POST /api/users` - sign up
* `GET /api/users/:id` - returns the user information and backed projects (find by joins table pledges)

### session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### projects
* `GET /api/projects` - returns the newest 12 projects
* `GET /api/projects/:id` - returns the project information
* `POST /api/projects` - creates a project
* `PATCH /api/projects/:id` - edit a project
* `DELETE /api/projects/:id` - remove a project

### pledge-levels
* `GET /api/projects/:id/pledge-levels` - returns all pledges for a project
* `POST /api/projects/:id/pledge-levels` - creates a pledge-level
* `PATCH /api/projects/:id/pledge-levels/:id` - edit a pledge-level
* `DELETE /api/projects/:id/pledge-levels/:id` - remove a pledge-level

### pledges
* `POST /api/projects/:id/pledges` - backer backs a project (create a pledge)

