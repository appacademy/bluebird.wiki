# API Endpoints

## `users`
+ `GET /api/users` - returns the user information for the User Search feature
+ `POST /api/users` - sign up

## `chirps`
+ `GET /api/chirps` - returns relevant tweets (filtered by `data`/`params`)
+ `GET /api/chirps/:id` - returns tweet
+ `POST /api/chirps` - creates a chirp
+ `PATCH /api/chirps/:id` - edit a chirp
+ `DELETE /api/chirps/:id` - remove a chirp

## `likes`
+ `POST /api/likes` - like a chirp
+ `DELETE /api/likes` - unlike a chirp

Note: likes does not include a `GET` route because these routes will render `GET /api/chirps/:id`. See [Sample State](sample-state).