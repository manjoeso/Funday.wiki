# Postgres Database Schema

## `users`
| column name       | data type | details                               |
|:------------------|:---------:|:--------------------------------------|
| `id`              | integer   | not null, primary key                 |
| `username`        | string    | not null, indexed, unique             |
| `name`            | string    | not null, limit: 20                   |
| `password_digest` | string    | not null                              |
| `session_token`   | string    | not null, indexed, unique             |
| `created_at`      | datetime  | not null                              |
| `updated_at`      | datetime  | not null                              |

// ask, username vs. email? both? 

+ index on `username, unique: true`
+ index on `session_token, unique: true`

## `boards`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 20               |
| `project_id`      | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `project_id`

## `projects`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `title`           | text      | not null, limit: 20               |
| `board_id`        | integer   | not null, indexed, foreign key    |
| `task_id`         | integer   | not null, indexed, foreign key    |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `board_id`
+ index on `task_id`

## `tasks`
| column name       | data type | details                           |
|:------------------|:---------:|:----------------------------------|
| `id`              | integer   | not null, primary key             |
| `project_id`      | integer   | not null, indexed, foreign key    |
| `taskee_id`       | integer   | not null, indexed, foreign key    |
| `title`           | string    | not null, limit: 20               |
| `status`          | string    |                                   |
| `due_date`        | datetime  |                                   |
| `created_at`      | datetime  | not null                          |
| `updated_at`      | datetime  | not null                          |

+ index on `project_id`
+ index on `taskee_id`
+ `taskee_id` references `users`
- Question, for 'status', there will be 3 options - "Done", "Working on it" and "Stuck", how do I convey this here?

