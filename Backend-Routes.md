# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns user information, will be used in Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `videos`
+ `GET /api/videos` - returns relevant videos (filtered by `data`/`params`)
+ `GET /api/videos/:id` - returns video information
+ `POST /api/videos` - creates a video
+ `PATCH /api/videos/:id` - edit a video
+ `DELETE /api/videos/:id` - remove a video

### `comments`
+ `GET /api/videos/:video_id/comments/` - get comments for a video
+ `POST /api/videos/:video_id/comments/` - add a comment to a video
+ `PATCH /api/comments/:id/` - update a comment
+ `DELETE /api/comments/:id/` - delete a comment

### `likes`
+ `POST /api/videos/:video_id/likes` - like a video
+ `DELETE /api/videos/:video_id/likes` - unlike a video
+ `POST /api/comments/:id/likes` - like a video
+ `DELETE /api/comments/:id/likes` - unlike a video

Note: likes does not include a `GET` route because we will have these routes render the `api/video/show.json.jbuilder` view. See [Sample State](sample-state).
