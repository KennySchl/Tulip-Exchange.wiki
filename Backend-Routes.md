# Backend Routes
## HTML
`GET / StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` - Returns the user information of balance and watchlists.
* `POST /api/users` - Sign up.
### `session`
* `POST /api/session` - Sign in.
* `DELETE /api/session` - Sign out.
### `stocks`
* `GET /api/stocks/:symbol` - Returns stock by symbol.
### `watchlists`
* `GET /api/watchlists` - Returns a watchlist.
* `POST /api/watchlists` - Create a watchlist.
* `PATCH /api/watchlists/:id` - Edit a watchlist.
* `DELTE /api/watchlists/:id` - Delete a watchlist.