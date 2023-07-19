### Frontend Routes and Components

* `/` 
  * `Splash Page`
   * Logged Out?
    * `/login` 
     * `SessionForm`
    * `/signup`
     * `SessionForm`
   * Logged In?
    * `NavBar`
    * `PostsIndex`
     * `/posts/new` (Create Post)
      * `PostForm`
    * `CommentsIndex`
     * `/comments/new` (Create Comment)
      * `CommentForm`
    * `FriendsIndex`

* `/users/:Id`
  * `UserShowPage` (Profile)
   * `PostsIndex`
     * `/posts/new` (Create Post)
      * `PostForm`
    * `CommentsIndex`
     * `/comments/new` (Create Comment)
      * `CommentForm`
   * `FriendsIndex`



