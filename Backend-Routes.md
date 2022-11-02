# Backend Routes

## HTML

* `GET /` - `RestaurantsController#index`

## API Endpoints

### `users`

* `POST /api/users` - sign up
* `GET /api/users/:user_id` - returns the logged in user's reservations and posted reports

### `session`

* `GET /api/session` - returns information about the currently logged in user, if one exists
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`

* `GET /api/restaurants` - returns relevant restaurants (filtered by `params`)
* `GET /api/restaurants/:restaurant_id` - returns a restaurant, including its reservation availability and its reports

### `reservations`

* `POST /api/reservations` - creates a new reservation
* `PATCH /api/reservations/:reservation_id` - edits a reservation
* `DELETE /api/reservations/:reservation_id` - deletes a reservation

### `reports`

* `POST /api/report` - creates a new report
* `PATCH /api/report/:report_id` - edits a report
* `DELETE /api/report/:report_id` - deletes a report
