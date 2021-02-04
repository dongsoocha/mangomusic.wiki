## HTML
* `GET /` `StaticPagesController#root`
# API Endpoints
### `users`
* `GET /api/users` - returns homepage, with artists and albums
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `artists`
* `GET /api/artists/:id` - returns artist page

### `albums`
* `GET /api/albums/:id` - returns album page

### `songs`
* `GET /api/albums/:album_id/songs/:id` - returns songs page