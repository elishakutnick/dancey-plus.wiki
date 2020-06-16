## `users`

| **column name       | data type | details**                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `name`            | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true

## `videos`
| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | integer   | not null, primary key |
| `title`      | string    | not null, indexed     |
| `created_at` | datetime  | not null              |
| `updated_at` | datetime  | not null              |

* omitted image_url and video_url  
* index on title

## `tags`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `name`       | integer   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

* index on name, unique: true

## `video_tags`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `tag_id`     | integer   | not null, indexed, unique |
| `video_id`   | integer   | not null, indexed, unique |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

* index on tag_id, unique: true
* index on video_id, unique: true

## `user_saved_video`
| column name  | data type | details                   |
|--------------|-----------|---------------------------|
| `id`         | integer   | not null, primary key     |
| `user_id`    | integer   | not null, indexed         |
| `video_id`   | integer   | not null                  |
| `created_at` | datetime  | not null                  |
| `updated_at` | datetime  | not null                  |

* index on user_id 
