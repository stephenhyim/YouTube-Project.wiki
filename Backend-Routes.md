# HTML
  * `GET / StaticPagesController#root`
# API Endpoints
###  `users`
  * `GET /api/users` - returns videos
  * `GET /api/users/:user_id/videos` - returns users uploaded videos and user bio
  * `POST /api/users` - sign up
###  `session`
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
###  `videos / comments`
  * `GET /api/videos` - returns relevant videos from search bar // takes me to my video db
  * `GET /api/videos/:id` - returns specific video's data
  * `POST /api/videos` - creates video // does this need to be nested under user to specify a user uploaded a video or is that done through the association?
  * `DELETE /api/videos/:id` - deletes video
### `comments`
  * `POST /api/comment` - add a comment to a video
  * `DELETE /api/comment/:id` - delete a comment to a video
### `likes`
  * `POST /api/likes` - like a video
  * `DELETE /api/likes/:id` - unlike a video

Note: comments and likes have no `GET` route. Both will come from the videos show page. 