# Postgres Database Schema
## `users`
| column name     | data type | details                       |
|-----------------|-----------|-------------------------------|
| `id`              | integer   | not null, unique, primary key |
| `email`           | string    | not null, unique, indexed     |
| `first_name`      | string    | not null, indexed             |
| `last_name`       | string    | not null, indexed             |
| `about`           | text      |                               |
| `education`       | text      |                               |
| `work`            | text      |                               |
| `session_token`   | string    | not null, indexed             |
| `password_digest` | string    | not null                      |
| `created_at`      | datetime  | not null                      |
| `updated_at`      | datetime  | not null                      |
- index on `email`
- index on `session_token` 
- index on `first_name` 
- index on `last_name`

## `posts`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | text      |                                |
| `position`    | string    | not null                       |
| `author_id`   | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
- index on `author_id`
- foreign key `author_id` refers to primary key `user_id`

## `comments`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | text      | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `post_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- index on `author_id` and `post_id` 
- foreign key `author_id` refers to primary key `id` in `users` table
- foreign key `post_id` refers to primary key `id` in `posts` table

## `connections` 
| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `connector_id` | integer   | not null, indexed, foreign key |
| `connectee_id` | integer   | not null, indexed, foreign key |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |
- foreign keys `connector_id` and `connectee_id` refer to `id` in `users` table
- index on `connector_id` 
- index on `connectee_id`

## `likes` 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `liker_id`   | integer   | not null, indexed, foreign key |
| `liked_id`   | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
- foreign key `liker_id` refers to `id` in `users` table
- foreign key `liked_id` refers to `id` in `posts` table
- index on `liker_id` and `liked_id` 
