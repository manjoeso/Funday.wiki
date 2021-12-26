# Postgres Database Schema

## ** PLEASE READ ** THESE COMMENTS ARE ONLY FOR CLARIFICATION

- The flow will be Workspace > Boards > Projects > Tasks
- Each team - essentially a collection of users - will belong to a workspace. When someone invites someone else to join with a code, they will
 be put into the same workspace. 
- Each workspace will have many boards, each board has projects, each projects have tasks.
- Tasks will have a joins table with users.
- Since a user could theoretically belong to multiple workspaces, I think workspace id should have user_id as a foreign key. Please let me know! 
 
## `users`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `email   `        | string    | not null, indexed, unique             |
| `name`            | string    | not null, limit: 20                   |
| `password_digest` | string    | not null                              |
| `session_token`   | string    | not null, indexed, unique             |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

+ index on `email, unique: true`
+ index on `session_token, unique: true`

## `workspaces`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | string    | not null    
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ need default string for `title`, which can be modified later on


## `boards`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 20               |
| `workspace_id`    | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `workspace_id`
+ `workspace_id` references `workspaces`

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

## `users_workspaces`

| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `workspace_id`    | integer   | not null, indexed, foreign key    |
| `user_id`         | integer   | not null, indexed, foreign key    |

- joins table for workspaces and users, since there is a "many to many" relationship. A user can have many workspaces, and a workspace can 
have many users
