# Users:
| column name     | data type | details                        | 
|-----------------|-----------|--------------------------------|
| id              | integer   | not null, primary key, indexed |       
| username        | string    | not null, unique, indexed      | 
| bio             | text      |                                | 
| avatar_url      | string    | not null                       | 
| email           | string    | not null, unique, indexed      |
| password_digest | string    | not null                       |
| session_token   | string    | not null, unique               |
| avatar_url      | string    |                                |
| created-at      | datetime  | not null                       |
| updated-at      | datetime  | not null                       |
# Posts
| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| image_url   | string    | not null, indexed     |
| author_id   | integer   | not null, indexed     |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

# Comments
| column name | data type | detials                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null,primary key           |
| body        | text      | not null,primary key           |
| author_id   | integer   | not null, indexed              |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# likes 
| column name | data type | detials                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null,primary key           |
| user_id     | integer   | not null, indexed              |
| post_id     | integer   | not null, indexed, foreign key |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

# Followers
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| followee_id | integer   | not null, foreign key, indexed |

# Followees
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, foreign key, indexed |
# Followings
| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| follower_id | integer   | not null, foreign key, indexed |
| followee_id | integer   | not null, foreign key, indexed |