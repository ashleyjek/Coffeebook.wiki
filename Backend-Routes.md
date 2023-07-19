## Backend Routes

### `users`
* `GET /api/users` retrieve all users
* `GET /api/users/:user_id` retrieve a single user
* `POST /api/users` create a user
* `PATCH /api/users/:user_id` update a user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `comments`
* `GET /api/comments` retrieve all comments
* `POST /api/comments` create a comment
* `PATCH /api/comments/:comment_id` update a comment
* `DELETE /api/comments/:comment_id` delete a comment

### `posts`
* `GET /api/posts` retrieve all posts
* `POST /api/posts` create a post
* `PATCH /api/posts/:post_id` update a post
* `DELETE /api/posts/:post_id` delete a post