# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `user_img_url`    | string    | optional                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `session_token, unique: true`
  
## `videos`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `description`        | string    | optional                       |
| `video_url`          | string    | not null                       |
| `uploader_id`        | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `uploader_id` references `users`
+ index on `uploader_id`
  
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `dislike`         | boolean   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `video_id` references `video`
+ index on `[:video_id, :user_id], unique: true`
+ index on `:user_id, unique: true`
+ `dislike` if `true` indicates that a user disliked a video

## `comments`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `video_id` references `video`
+ index on `[:video_id, :user_id], unique: true`
+ index on `:user_id, unique: true`

# Schema for Bonus Features
## `views`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `video_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `video_id` references `video`

## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `dislike`         | boolean   | not null                       |
| `user_id`         | integer   | not null, indexed, foreign key |
| `likeable_type`   | string    | not null, indexed              |             
| `likeable_id`     | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `likeable_type` and `likeable_id` enable polymorphic associations for `likes`
+ this will replace the original table for video `likes` and allow users to like comments
+ index on `[:likeable_type, :likeable_id, :user_id], unique: true`
+ `dislike` if `true` indicates that a user disliked a video/comment

## `channels`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, unique               |
| `description`        | string    | optional                       |
| `user_id` .          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `user_id` references `users`
+ this may change the `videos` table in the future by making a `video` belong to a `channel` instead of a `user`

## `subscriptions`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `subscriber_id`   | integer   | not null, indexed, foreign key |
| `channel_id`      | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `subscriber_id` references `users`
+ `channel_id` references `channels`
+ index on `[:subscriber_id, :channel_id], unique: true`

## `playlists`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `owner_id`        | integer   | not null, indexed, foreign key |
| `title`           | string    | not null, indexed              |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `owner_id` references `users`
+ `users` can have many `playlists`

## `playlist_videos`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `video_id`        | integer   | not null, indexed, foreign key |
| `playlist_id`     | string    | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `video_id` references `videos`
+ `playlist_id` references `playlists`
