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
<code>description</code> | text | not null
<code>artist_picture</code> | bytea | not null



## <code>albums</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>artist_id</code> | integer | not null, indexed, foreign key
<code>album_name</code> | string | not null
<code>recording_date</code> | integer | not null
<code>misc_info</code> | text | not null
<code>created_at</code> | datetime | not null
<code>updated_at</code> | datetime | not null
* <code>artist_id</code> references <code>artists</code>
* index on <code>artist_id</code>

## <code>songs</code>
column name | data type | details
----------- | --------- | -------
<code>id</code> | integer | not null, primary key
<code>name</code> | string | not null, unique
<code>album_id</code> | integer | not null, indexed, foreign key
<code>audio</code> | bytea | not null, unique
<code>created_at</code> | datetime | not null
<code>updated_at</code> | datetime | not null
* <code>album_id</code> references <code>albums</code>
* index on <code>album_id</code>
