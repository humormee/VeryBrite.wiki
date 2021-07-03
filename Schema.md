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

* `username`,`name`, `email` and `session_token` are indexed for efficient searching
* users of a `has_many` relationship to events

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

* `title` and `author_id` are indexed
* `author_id` is a foreign key and indexed
    *`author_id` is a has a `belongs_to` association that references users table

### Registration

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary     |
| event_id    | integer   | not null, foreign key |
| attendee_id | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `event_id` if a foreign key with a `belongs_to` association to the events table
* `attendee_id` has a foreign key with a `belongs_to` association to the users table
* the Registration table serves as a joins table between users and events

### Categories

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, primary |
| type        | string    | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |

> categories is not a necessary table and may be replaced with a class variable

### Bookmarks

| column name | data type | details           |
|-------------|-----------|-------------------|
| id          | integer   | not null, primary |
| event_id    | integer   | not null, indexed |
| user_id     | integer   | not null, indexed |
| created_at  | datetime  | not null          |
| updated_at  | datetime  | not null          |

* `event_id` and `user_id` are indexed