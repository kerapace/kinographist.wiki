#Backend Routes

## HTML
* `GET /` `StaticPagesController#root`
## API Endpoints
### `users`
* `GET /api/users` Returns all user data for index / search feature
* `POST /api/users` Registers a new user
* `DELETE /api/users/:id` Lets a user delete their account, removing all their associated user info
### `session`
* `CREATE /api/session` Logs in a user
* `DELETE /api/session` Logs out a user
### `films`
* `GET api/flims/:id` Returns all information associated with a specific film
* `POST api/films/` Initializes new page for a film, populating it with data from TMDb
* `PATCH api/films/:id` Refreshes film information in database by loading from TMDb
### `reviews`
* `GET api/reviews/:id` Gets data from a specific film review, including all likes and comments
* `POST api/reviews/` Creates new review for a given film
* `PATCH api/reviews/:id` Edits a given film review
* `DELETE api/reviews/:id` Deletes a given review, removing it from user and film pages
### `likes`
* `POST api/likes` Likes a review
* `DELETE api/likes/:id` Removes a like
### `comments`
* `POST api/comments` Creates a comment
* `DELETE api/comments/:id` Deletes a comment
### `lists`
* `GET api/lists/:id` Retrieves a list
* `POST api/lists/` Creates a new list
* `PATCH api/lists/:id` Modifies an existing list
* `DELETE api/lists/:id` Removes a list