# Backend Routes
## HTML
* `GET /` StatePagesController#root
## API Endpoints
### `users`
* `GET /api/users`
  * returns the user information of displayed posts for the newsfeed
* `POST /api/users`
  * sign up
* `GET /api/users/:id`
  * returns the current user's information
* `PATCH /api/users/:id`
  * edits the current user's information
### `session`
* `POST /api/session` 
  * log in
*  `DELETE /api/session` 
   * log out
### `posts`
* `GET /api/posts` 
  * returns all posts on newsfeed
* `POST /api/posts` 
  * create a post
* `GET /api/users/:user_id/posts` 
  * returns all posts of a user
* `GET /api/posts/:id` 
  * returns a post
* `PATCH /api/posts/:id` 
  * edit a post 
* `DELETE /api/posts/:id` 
  * remove a post
### `comments`
* `GET /api/posts/:post_id/comments` 
  * returns all comments for a post
* `POST /api/posts/:post_id/comments` 
  * create a comment
* `PATCH /api/comments/:comment_id` 
  * edit a comment 
* `DELETE /api/comments/:comment_id` 
  * remove a comment
### `friend_requests`
* `POST /api/friend_requests`
   * send a friend request
* `DELETE /api/friend_requests/:id`
   * remove a friend request
### `likes`
* `POST /api/posts/:post_id/likes`
  * like a post
* `DELETE /api/posts/:post_id/likes`
  * unlike a post
* `POST /api/comments/:comment_id/likes`
  * like a comment
* `DELETE /api/comments/:comment_id/likes`
  * unlike a comment
---
Note: friend_requests, and likes do not include a `GET` route as this data will be associated and rendered with a specific post or user.