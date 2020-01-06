## Database Schema
### `videos`
| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| title           | string        | not null                  |
| user_id         | integer       | not null, foreign key     |
| like_ids        | array         |                           |
| comment_ids     | array         |                           |
| created_at      | datetime      | not null                  |

### `users`
| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| username        | string        | not null                  |
| password_digest | string        | not null                  |
| session_token   | string        | not null                  |
| video_ids       | array         |                           |
| comment_ids     | array         |                           |
| created_at      | datetime      | not null                  |

### `likes`
| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| dislike?        | boolean       | not null                  |
| likeable_type   | string        | not null                  |
| likeable_id     | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |

### `comments`
| **column name** | **data type** | **details**               |
| --------------- |:-------------:| ------------------------- |
| id              | integer       | not null, primary key     |
| body            | string        | not null                  |
| author_id       | integer       | not null, foreign key     |
| video_id        | integer       | not null, foreign key     |
| created_at      | datetime      | not null                  |