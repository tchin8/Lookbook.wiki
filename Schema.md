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
`created_at`    | datetime      | not null
`updated_at`    | datetime      | not null
* index on `email, unique: true`
* index on `session_token, unique: true`

## `posts`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`author_id`   | integer       | not null, indexed, foreign key
`wall_id`     | integer       | not null, indexed, foreign key
`body`        | string        | not null
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `author_id`
* index on `wall_id`
* `author_id` and `wall_id` reference `users`

## `comments`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`author_id`   | integer       | not null, indexed, foreign key
`post_id`     | integer       | not null, indexed, foreign key
`parent_comment_id`| integer | optional
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* index on `author_id`
* index on `post_id`
* `author_id` references `users`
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
* index on `requester_id`
* index on `requestee_id`
* `requester_id` and `requestee_id` reference `users`
