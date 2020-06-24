## HTML
* GET / StaticPagesController#root

## API Endpoints
### `Session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `Users`
* `GET /api/users/:id` - returns the user's information
* `POST /api/users` - sign up
* `PATCH /api/users/:id` - update the user's information
* `DELETE /api/users/:id` - delete the user's profile

### `Videos`
* `GET /api/videos` - displays all videos
* `GET /api/videos/:id` - returns specific video
* `GET /api/tags/` - returns list of all tags
* `GET /api/tags/:tag_id/videos` - returns all videos under specific tag

### `Watchlist`
* `POST /api/videos/:id/user_saved_video` - adds video to Watchlist
* `DELETE /api/videos/:id/user_saved_video` - removes selected video from Watchlist
* `GET /api/user_saved_video` - returns current user's videos in Watchlist