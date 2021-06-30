### `session`
* `POST /api/session` - sign in a user
* `DELETE /api/session` - sign out a user

### `users`
* `POST /api/users` - sign up a user
* `GET /api/users` - display user profile
* `PATCH /api/users/:id` - update a specific user profile
* `DELETE /api/users/:id` - delete a specific user profile

### `events`
* `POST /api/events` - create a new event
* `GET /api/events` - lists all events
* `GET /api/events/:id` - show page for specific event
* `PATCH /api/events/:id` - update a specific event
* `DELETE /api/events/:id` - delete a specific event

### `registrations`
* `POST /api/events/:id/registrations` - register for a event
* `DELETE /api/registrations/:id` - delete registration for an event

### `bookmarks`
* `POST /api/events/:event_id/bookmarks` - user bookmarks an event
* `DELETE /api/bookmarks/:id` - delete the bookmark