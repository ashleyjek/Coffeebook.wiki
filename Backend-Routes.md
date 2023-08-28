## Backend Routes

### `users`
* `GET /api/users` retrieve all users
* `GET /api/users/:user_id` retrieve a single user
* `POST /api/users` create a user
* `PATCH /api/users/:user_id` update a user

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/posts` retrieve all posts
* `GET /api/posts/:post_id` retrieve a single post
* `POST /api/posts` create a post
* `PATCH /api/posts/:post_id` update a post
* `DELETE /api/posts/:post_id` delete a post

### `comments`
* `GET /api/comments` retrieve all comments
* `GET /api/comments/:comment_id` retrieve a single comment 
* `POST /api/comments` create a comment
* `PATCH /api/comments/:comment_id` update a comment
* `DELETE /api/comments/:comment_id` delete a comment

### `friendships` 
* `GET /api/friendships` retrieve all friendships
* `GET /api/friendships/:friendship_id` retrieve a single friendship
* `POST /api/friendships/new` create a friendship
* `DELETE /api/friendship/:friendship_id` delete a friendship

### `likes`
* `GET /api/likes` retrieve all likes
* `POST /api/likes/new` create a like
* `DELETE /api/likes/:like_id` remove a like 
