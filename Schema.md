# Postgres Database Schema

### `users`
column name   | data type     | details 
------------- |---------------| --------
`fname`       | string        | not null, primary key
`lname`       | string        | not null
`email`       | string        | not null
`birthday`    |          | not null
`gender`      | string        | not null
`password_digest`| string        | not null
`session_token`  | string        | not null
`created_at`    | datetime        | not null
`updated_at`    | datetime        | not null