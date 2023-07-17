# Postgres Database Schema

## Users 

| column name       | data type | details                  |
|-------------------|-----------|--------------------------|
| `id`              | integer   | not null, primary key    |
| `email`           | string    | not null indexed, unique |
| `first name`      | string    | not null                 |
| `last name`       | string    | not null                 |
| `birthday`        | date      | not null                 |
| `gender`          | string    | not null                 |
| `password_digest` | string    | not null                 |
| `session_token`   | string    | not null indexed, unique |
| `created_at`      | datetime  | not null                 |
| `updated_at`      | datetime  | not null                 |

## Posts

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `author_id`  | integer   | not null, indexed, foreign key |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |


## Comments 

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `author_id`         | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | not null, indexed, foreign key |
| `body`              | text      | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |
