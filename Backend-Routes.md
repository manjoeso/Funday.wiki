# Backend Routes

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `GET /api/workspaces/:workspace_id/users` - returns all users affiliated with a workspace
- `PATCH /api/users/:id` - edit a user (only when id is current user)

### `session`
- `POST /api/session` - log in - returns current user information
- `DELETE api/session` - log out

### `boards`
- `GET /api/users/:id/boards` - returns all boards affiliated with a user (current user)
- `GET /api/boards/:id` - returns the information for a single board's page, including its title and project(s)
- `POST /api/boards` - creates a new board
- `PATCH /api/board/:id` - edits a particular board, returns that board's new information
- `DELETE /api/board/:id` - deletes a board, and deletes it's projects, and project's tasks

### `projects`
- `GET /api/project/:id` - returns the information for a single project, including its title and tasks
- `POST /api/projects` - creates a new project
- `POST /api/tasks/:task_id/projects` - returns all associated tasks given a project id
- `PATCH /api/projects/:id` - edits a particular reply and returns the reply's new information
- `DELETE /api/projects/:id` - deletes a reply

### `tasks`
- `GET /api/users/:user_id/tasks` - returns meow information and some user information of the liked meows for the 'likes' tab of the user profile page
- `POST /api/tasks` - creates a new task
- `PATCH /api/tasks/:id` - edits a particular task and returns the task's new information
- `DELETE /api/tasks/:id` - Removes a task from a project
