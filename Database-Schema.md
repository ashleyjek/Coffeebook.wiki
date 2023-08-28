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
* has_many: posts
* has_many: wall_posts
* has_many: comments
* has_many: friendships
* has_many: friends
* has_many: friends_posts
* has_many: wall_post_authors

## Posts

| column name        | data type | details                        |
|--------------------|-----------|--------------------------------|
| `id`               | integer   | not null, primary key          |
| `author_id`        | integer   | not null, indexed, foreign key |
| `profile_user_id`  | integer   | indexed, foreign key           |
| `body`             | text      | not null                       |
| `created_at`.      | datetime  | not null                       |
| `updated_at`.      | datetime  | not null                       |

* indexed on: author_id
* indexed_on: profile_user_id
* foreign key: author_id 
* foreign key: profile_user_id
* belongs_to: author
* has_many: comments
* belongs_to: profile
* has_many: likes 
* has_one_attached: photo

## Comments 

| column name         | data type | details                        |
|---------------------|-----------|--------------------------------|
| `id`                | integer   | not null, primary key          |
| `author_id`         | integer   | not null, indexed, foreign key |
| `post_id`           | integer   | not null, indexed, foreign key |
| `body`              | text      | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* indexed on: author_id
* indexed on: post_id
* foreign_key: author_id
* foreign_key: post_id
* belongs_to: author
* belongs_to: post
* has_many: likes

## Friendship

| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `friend_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* indexed on: user_id
* indexed on: friend_id
* foreign_key: user_id
* foriegn_key: friend_id
* belongs_to: user
* belongs_to: friend

## Like

| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `liker_id`      | integer   | not null, foreign key          |
| `likeable_type` | string    | not null, indexed              |
| `likeable_id`   | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* indexed on: likeable_id, likeable_type
* foreign_key: liker_id
* foreign_key: likdable_id
* belongs_to: liker
* belongs_to: likeable, polymorphic: true


