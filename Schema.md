# Postgres Database Schema

## `users`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`fname`       | string        | not null
`lname`       | string        | not null
`email`       | string        | not null
`birthday`    | date          | not null
`gender`      | string        | not null
`password_digest`| string       | not null
`session_token`  | string       | not null
`created_at`    | datetime      | not null
`updated_at`    | datetime      | not null


## `posts`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`author_id`   | integer       | not null, foreign key
`wall_id`     | integer       | not null, foreign key
`body`        | string        | not null
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* `author_id` and `wall_id` reference `users`


## `comments`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`author_id`   | integer       | not null, foreign key
`post_id`     | integer       | not null, foreign key
`parent_comment_id`| integer | 
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* `author_id` references `users`
* `post_id` references `posts`


## `friends`
column name   | data type     | details 
------------- |---------------| --------
`id`          | integer       | not null, primary key
`requester_id`  | integer       | not null, foreign key
`requestee_id`  | integer       | not null, foreign key
`status`        | string        | 
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null
* `requester_id` and `requestee_id` reference `users`