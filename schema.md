# Postgres Database schema
## <code>users</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>email</code> | string | not null, indexed, unique
<code>password_digest</code> | string | not null
<code>session_token</code> | string | not null, indexed, unique
<code>created_at</code> | datetime | not null
<code>updated_at</code> | datetime | not null
* index on <code>email, unique: true</code>
* index on <code>session_token, unique: true</code>

## <code>artists</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>name</code> | string | not null
<code>description</code> | text | not null




## <code>albums</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>artist_id</code> | integer | not null, indexed, foreign key
<code>album_name</code> | string | not null
<code>release_date</code> | string | not null
* <code>artist_id</code> references <code>artists</code>
* index on <code>artist_id</code>

## <code>songs</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>album_id</code> | integer | not null, indexed, foreign key
<code>name</code> | string | not null, unique
<code>track_number</code> | integer | not null
* <code>album_id</code> references <code>albums</code>
* index on <code>album_id</code>

## <code>playlists</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>name</code> | string | not null, indexed
<code>user_id</code> | integer | not null, indexed, foreign key

* `user_id` and `name` must be unique combination
* index on `name`
* index on `user_id`
* `user_id` references `users`

## `playlist_songs`
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
`playlist_id` | integer | not null, foreign key
<code>song_id</code> | integer | not null, indexed, foreign key
* `playlist_id` references `playlists`
* `song_id` references `songs`


