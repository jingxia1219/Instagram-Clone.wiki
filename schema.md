# Users:
| column name     | data type | details                        | USERS |
|-----------------|-----------|--------------------------------|-------|
| id              | integer   | not null, primary key, indexed |       |
| username        | string    | not null, unique, indexed      |       |
| email           | string    | not null, unique, indexed      |       |
| password_digest | string    | not null                       |       |
| session_token   | string    | not null, unique               |       |
| avatar_url      | string    |                                |       |
| created-at      | datetime  | not null                       |       |
| updated-at      | datetime  | not null                       |       |
# Post
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| image_url   | string    | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

