# Postgres Database Schema

## ** PLEASE READ ** THESE COMMENTS ARE ONLY FOR CLARIFICATION

- The flow will be Workspace > Boards > Projects > Tasks
- Each team - essentially a collection of users - will belong to a workspace. When someone invites someone else to join with a code, they will
 be put into the same workspace. 
- Each workspace will have many boards, each board has projects, each projects have tasks.
- Tasks will have a joins table with users. How should I structure the workspaces table? Is it okay to just have user_id under workspace? Or 
- should I make a workspace_id on the user since a user will have one workspace? Sorry for the confusion, I re-shaped my MVPs after having worked on the schema the first time.
 
## `users`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `email   `        | string    | not null, indexed, unique             |
| `name`            | string    | not null, limit: 20                   |
| `workspace_id`    | integer   | not null, foreign key                |
| `password_digest` | string    | not null                              |
| `session_token`   | string    | not null, indexed, unique             |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `workspaces`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `board_id`        | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `board_id`
+ `board_id` references `projects`

## `boards`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 20               |
| `project_id`      | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `project_id`
+ `project_id` references `boards`

## `projects`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 20               |
| `board_id`        | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `board_id`
+ `board_id` references `boards`

## `tasks`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `project_id`      | integer   | not null, indexed, foreign key    |
| `title`           | string    | not null, limit: 20               |
| `status`          | string    |                                   |
| `due_date`        | datetime  |                                   |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `project_id`
- Question, for 'status', there will be 3 options - "Done", "Working on it" and "Stuck", how do I convey this here?

## `users_tasks`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `task_id`         | integer   | not null, indexed, foreign key    |
| `user_id`         | integer   | not null, indexed, foreign key    |

- joins table for tasks and users, since there is a "many to many" relationship between the two. A user can have many tasks,
and a task can have many users.

+ index on `task_id`
+ `task_id` references `tasks`
+ index on `user_id`
+ `user_id` references `users`

