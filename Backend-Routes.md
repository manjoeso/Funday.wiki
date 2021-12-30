# Backend Routes

David - one question: Given that a "workspace" is basically a team that a user "belongs_to", what is the best way to "add" a user to the team?
Would this just be adding a POST route on the workspaces to add a user? Please clarify since i'm not certain how to handle this. Thank you!

## HTML

- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/:id` - edit a user (only when id is current user)
- `DELETE /api/users/:id` - deletes a user

### `session`
- `POST /api/session` - log in - returns current user information
- `DELETE api/session` - log out

### `workspaces`
- `GET /api/workspaces/:id` - returns all associated information with a workspace
- `GET /api/workspaces` - returns all workspaces and associated information
- `POST /api/workspaces` - creates a new workspace (this will happen only once per workspace/team). Needs to associate to current user.
- `PATCH /api/workspaces/:id` - edits a particular workspace, returns that workspace's new information
- `DELETE /api/workspace/:id` - deletes a workspace, deletes it's subsequent boards, projects and tasks

### `boards`
- `GET /api/boards/:id` - returns the information for a single board
- `POST /api/boards` - creates a new board
- `PATCH /api/board/:id` - edits a board, returns that board's new information
- `DELETE /api/boards/:id` - deletes a board, and deletes it's subsequent projects, and tasks

### `projects`
- `GET /api/projects/:id` - returns the information for a single project, including its title and tasks
- `POST /api/projects` - creates a new project
- `PATCH /api/projects/:id` - edits a particular reply and returns the reply's new information
- `DELETE /api/projects/:id` - deletes a project and it's subsequent tasks

### `tasks`
- `GET /api/tasks/:id` - returns the information for a single task
- `POST /api/tasks` - creates a new task
- `PATCH /api/tasks/:id` - edits a particular task and returns the task's new information
- `DELETE /api/tasks/:id` - Removes a task from a project

### `users_workspaces`
- `POST /api/users_workspaces` - adds a user to a workspace
= `DELETE /api/users_workspaces/:id` - removes a user from a workspace

### `users_tasks`
- `POST /api/users_tasks` - adds a user to a task
= `DELETE /api/users_tasks/:id` - removes a user from a task