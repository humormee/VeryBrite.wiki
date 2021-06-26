### Users

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary         |
| email           | string    | not null, indexed, unique |
| name            | string    | not null, indexed         |
| username        | string    | not null, indexed, unique |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

### Events

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary              |
| title       | string    | not null, indexed              |
| description | text      | not null                       |
| author_id   | string    | not null, indexed, foreign key |
| date        | datetime  | not null                       |
| type        | string    | not null                       |
| start_time  | datetime  | not null                       |
| end_time    | datetime  | not null                       |
| created_at  | datetime  | not null                       |
| updated_at  | datetime  | not null                       |

### Registration

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary     |
| event_id    | integer   | not null, foreign key |
| attendee_id | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

### Categories

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, primary |
| type        | string    | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |

### Bookmarks

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, primary |
| event_id    | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |