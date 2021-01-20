# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email        | string    | not null, unique, indexed   |
| nickname        | string    | unique, indexed   |
| firstname           | string    | not null |
| lastname           | string    | not null |
| phone_number           | integer    | (optional) - no constraints |
| birthdate           | date    | not null |
| gender           | string    | not null |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- User has many Videos
- User has many comments through Video
- User has many likes through Video


# Videos
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| title          | string    | not null |
| description         | text    | not null |
| user_id | integer    | not null, indexed, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Video belongs to User
- Video has many Comments
- Video has many Likes


# Comments
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| body          | text    | not null |
| parent_comment_id | integer    | foreign key, index |
| user_id | integer    | not null, indexed, foreign key |
| video_id | integer    | not null, indexed, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Comment belongs to User
- Comment belongs to Video
- Comment has many Likes

# Likes
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id | integer    | not null, indexed, foreign key |
| video_id | integer    | not null, indexed, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Likes belong to User