# Backend Routes

David - one question: Given that a "workspace" is basically a team that a user "belongs_to", what is the best way to "add" a user to the team?
Would this just be adding a POST route on the workspaces to add a user? Please clarify since i'm not certain how to handle this. Thank you!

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

### `workspaces`
- `GET /api/workspaces/:user_id/workspaces` - returns all workspaces affiliated with a user (current user)
- `POST /api/workspaces` - creates a new workspace (this will happen only once per workspace/team). Needs to associate to current user.
- `PATCH /api/workspaces/:workspace_id` - edits a particular workspace, returns that workspace's new information
- `DELETE /api/workspace/:workspace_id` - deletes a workspace, deletes it's subsequent boards, projects and tasks

### `boards`
- `GET /api/boards/:board_id` - returns the information for a single board
- `GET /api/boards/:board_id/projects` - returns all projects associated with a board
- `POST /api/boards` - creates a new board
- `PATCH /api/board/:board_id` - edits a board, returns that board's new information
- `DELETE /api/boards/:board_id` - deletes a board, and deletes it's subsequent projects, and tasks

### `projects`
- `GET /api/projects/:project_id` - returns the information for a single project, including its title and tasks
- `GET /api/projects/:project_id/tasks` - returns tasks for a given project id
- `POST /api/projects` - creates a new project
- `PATCH /api/projects/:project_id` - edits a particular reply and returns the reply's new information
- `DELETE /api/projects/:project_id` - deletes a project and it's subsequent tasks

### `tasks`
- `GET /api/tasks/:task_id` - returns the information for a single task
- `POST /api/tasks` - creates a new task
- `PATCH /api/tasks/:id` - edits a particular task and returns the task's new information
- `DELETE /api/tasks/:id` - Removes a task from a project
