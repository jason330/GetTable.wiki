# Backend Routes

## HTML

* `GET /` - `RestaurantsController#index`

## API Endpoints

### `users`

* `POST /api/users` - sign up

### `session`

* `POST /api/session` - sign in
* `DELETE /api/session` - sign out

### `restaurants`

* `GET /api/restaurants` - returns relevant restaurants (filtered by `params`)
* `GET /api/restaurants/:id` - returns a restaurant

### `reservations`

* `POST /api/booking` - creates a new reservation
* `PATCH /api/booking` - edits a reservation
* `DELETE /api/booking` - deletes a reservation

### `reports`

* `POST /api/report` - creates a new report
* `PATCH /api/report` - edits a report
* `DELETE /api/report` - deletes a report
