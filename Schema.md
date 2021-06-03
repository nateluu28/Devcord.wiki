# Postgres Database Schema
 

## users
| column name     | data type | details                     |
|-----------------|-----------|-----------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true
* index on `server_id`, unique: true
* user `has many` servers (as owner)
* user `has many` channels through servers (as owner)
* user `has many` messages, dependent: :destroy

## channelMessages 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `channel_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `author_id` references `users`
* `channel_id` references `channels`
* index on [`author_id`, `channel_id`]

## directMessages 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `body`       | string    | not null                       |
| `author_id`  | integer   | not null, indexed, foreign key |
| `receiver_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `author_id`, `receiver_id` references `users`
* index on [`author_id`, `receiver_id`]

## channels
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`        | integer   | not null, primary key          |
| `name`      | string    | not null                       |
| `server_id` | integer   | not null, indexed, foreign key |
* `server_id` references `servers`
* index on `server_id`

## servers
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `name`        | string    | not null                       |
| `description` | string    | not null                       |
| `owner_id`    | integer   | not null, indexed, foreign key |
* `owner_id` references `users`
* index on `owner_id`

## reactions 
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `type`       | string    | not null                       |
| `reactor_id` | integer   | not null, indexed, foreign key |
| `message_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |
* `reactor_id` references `users`
* `message_id` references `messages`
* index on [`reactor_id`, `message_id`]

## memberships 
| column name  | data type | details                           |
|--------------|-----------|-----------------------------------|
| `id`            | integer   | not null, primary key          |
| `user_id`       | integer    | not null                      |
| `server_id `    | integer   | not null, indexed, foreign key |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |
