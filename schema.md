# Postgres Database schema
## users
column name | data type | details
----------- | --------- | -------
<mark>id</mark> | integer | not null, primary key
email | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null
* index on email, unique: true
* index on session_token, unique: true

## artists
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
description | text | not null
artist_picture | bytea | not null



## albums
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
artist_id | integer | not null, indexed, foreign key
album_name | string | not null
recording_date | integer | not null
misc_info | text | not null
created_at | datetime | not null
updated_at | datetime | not null
* artist_id references artists
* index on artist_id

## songs
column name | data type | details
----------- | --------- | -------
id | integer | not null, primary key
name | string | not null, unique
album_id | integer | not null, indexed, foreign key
audio | bytea | not null, unique
created_at | datetime | not null
updated_at | datetime | not null
* album_id references albums
* index on album_id
