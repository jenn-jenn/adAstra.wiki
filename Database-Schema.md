## `users`
| Column Name     | Data Type | Details                   |
|:------------------|:-----------:|:----------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |


## `events`
| Column_name      | Data type | Details               |
|------------------|-----------|-----------------------|
| `id`             | integer   | not null, primary key |
| `title`          | string    | not null              |
| `start_date`     | date      | not null              |
| `end_date`       | date      | not null              |
| `start_dateTime` | datetime  | not null              |
| `end_dateTime`   | datetime  | not null              |
| `description`    | string    | not null              |
| `timeZone`       | string    | not null              |
| `creator_id`     | integer   | not null              |
| `created_at`     | datetime  | not null              |
| `updated_at`     | datetime  | not null              |


## `posts`
| Column_name   | Data type | Details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `title`       | string    | not null              |
| `body`        | string    | not null              |
| `author_id`   | integer   | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

## `comments`
| column_name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `body`       | string    | not null              |
| `postId`     | string    |                       |
| `user_id`    | integer   | not null              |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

