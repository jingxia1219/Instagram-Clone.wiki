Users:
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
|                 |           |                                |       |

