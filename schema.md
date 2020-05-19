# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `name`            | string    | not null                  |
| `email`           | string    | not null, indexed, unique |         
| `token_count`     | integer   | not null                  |
| `crew_id`         | integer   | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ foreign key `crew_id` references `crews(id)`
  
## `crews`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
  
## `user_settings`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `location`        | integer   | |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ foreign key `user_id` references `users(id)`  
+ `chirp_id` references `chirps`
+ index on `[:chirp_id, :user_id], unique: true`

// We don't need a separate index for `chirp_id` or `user_id` because the first index adds it for us.