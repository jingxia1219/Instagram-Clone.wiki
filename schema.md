# Database Schema
##  `users`
| column name     | data type | details                        | 
|-----------------|-----------|--------------------------------|
| `id `             | integer   | not null, primary key, indexed |       
| `username`        | string    | not null, unique, indexed      | 
| `bio`             | text      |                                | 
| `avatar_url `     | string    | not null                       | 
| `email`           | string    | not null, unique, indexed      |
| `password_digest` | string    | not null                       |
| `session_token `  | string    | not null, unique               |
|` avatar_url`      | string    |                                |
| `created-at `     | datetime  | not null                       |
| `updated-at  `    | datetime  | not null                       |
* index on `username, unique: true `
* index on `session_token, unique:true `
## `Posts`
| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id `         | integer   | not null, primary key |
| `image_url`   | string    | not null, indexed     |
| `author_id  ` | integer   | not null, indexed     |
| `created_at ` | datetime  | not null              |
| `updated_at ` | datetime  | not null              |
* author_id references `users` 
* index on `author_id `

## `Comments`
| column name | data type | detials                                     |
|-------------|-----------|---------------------------------------------|
| `id  `                     | integer   | not null,primary key           |
| `body `                    | text      | not null,primary key           |
| `parent_comment_id `       | text      | not null,primary key           |
| `author_id `               | integer   | not null, indexed              |
| `post_id`                  | integer   | not null, indexed, foreign key |
| `created_at`               | datetime  | not null                       |
| `updated_at`               | datetime  | not null                       |
* author_id `references users `
* parent_comment_id `references comments `
* index on `author_id `
* index on `parent_comment_id `
## `likes `
| column name | data type | detials                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null,primary key           |
| `user_id `    | integer   | not null, indexed              |
| `post_id`     | integer   | not null, indexed, foreign key |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* `user_id `references `users `
* `post_id` references `posts `
* index on `[:post_id,:user_id], unique: true `
* index on `:user_id, unique: true `
## `Followers`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `followee_id` | integer   | not null, foreign key, indexed |
* `followee_id` references users
* index on `followee_id`
## `Followees`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
|` id`          | integer   | not null, primary key          |
| `follower_id` | integer   | not null, foreign key, indexed |
* `follower_id` references users
* index on `follower_id`
## `Followings`
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id `         | integer   | not null, primary key          |
| `follower_id` | integer   | not null, foreign key, indexed |
| `followee_id` | integer   | not null, foreign key, indexed |
* index on `follower_id`
* index on `followee_id`