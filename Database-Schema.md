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

* indexed on: email
* indexed on: session_token
* has_may: posts
* has_many: comments
* has_many: friends

## Posts

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `author_id`  | integer   | not null, indexed, foreign key |
| `body`       | text      | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* foreign key: author_id 
* belongs_to: user
* has_many: comments

## Comments 

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `author_id`         | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key |
| `body`              | text      | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* foreign_key: author_id
* belongs_to: user
* belongs_to: post

## Friends

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `friend_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* foreign_key: user_id
* belongs_to: user

