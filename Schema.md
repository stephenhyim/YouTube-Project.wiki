# Users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- index on `username, unique: true`
- index on `email, unique: true`
- index on `session_token, unique: true`
- User has many Videos


# Videos
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| title          | string    | not null |
| uploader_id | integer    | not null, indexed, foreign key |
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
| author_id | integer    | not null, indexed, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Comment belongs to User
- Comment has many Likes

# Likes
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| user_id | integer    | not null, indexed, foreign key |
| video_id | integer    | not null, indexed, foreign key |
| author_id | integer    | not null, indexed, foreign key |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

- Likes belongs to Video
- Likes belong to User