# Postgres Database Schema

## `users`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`fname`       | string        | not null
`lname`       | string        | not null
`email`       | string        | not null, indexed, unique
`birthday`    | date          | not null
`gender`      | string        | not null
`password_digest`| string       | not null, indexed, unique
`session_token`  | string       | not null
`bio`           | string       | optional
`current_city`  | string       | optional
`workplace`     | string       | optional
`school`        | string       | optional
`hometown`      | string       | optional
`relationship_status`  | string       | optional
`created_at`    | datetime      | not null
`updated_at`    | datetime      | not null
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`author_id`   | integer       | not null, indexed, foreign key
`user_id`     | integer       | not null, indexed, foreign key
`body`        | string        | not null
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `author_id`
* index on `user_id`
* `author_id` and `user_id` reference `users`

## `comments`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`user_id`   | integer       | not null, indexed, foreign key
`post_id`     | integer       | not null, indexed, foreign key
`body`        | string        | not null
`parent_comment_id`| integer | optional
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `user_id`
* index on `post_id`
* `user_id` references `users`
* `post_id` references `posts`


## `friend_requests`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`requester_id`  | integer       | not null, indexed, foreign key
`requestee_id`  | integer       | not null, indexed, foreign key
`status`        | boolean         | not null 
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `[requester_id, requestee_id], unique: true`
* `requester_id` and `requestee_id` reference `users`


## `likes`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`user_id`     | integer       | not null, indexed, foreign key
`post_id`     | integer       | optional
`comment_id`  | integer       | optional
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `user_id`
* `user_id` references `users`
* `post_id` references `posts`
* `comment_id` references `comments`