# Backend Routes

## HTML

* `GET /` - `RestaurantsController#index`

## API Endpoints

### `users`

* `POST /api/users` - sign up
* `GET /api/users/:userId` - returns the logged in user's reservations and posted reports

### `session`

* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `restaurants`

* `GET /api/restaurants` - returns relevant restaurants (filtered by `params`)
* `GET /api/restaurants/:restaurantId` - returns a restaurant, including its reservation availability and its reports

### `reservations`

* `POST /api/reservations` - creates a new reservation
* `PATCH /api/reservations/:reservationId` - edits a reservation
* `DELETE /api/reservations/:reservationId` - deletes a reservation

### `reports`

* `POST /api/report` - creates a new report
* `PATCH /api/report/:reportId` - edits a report
* `DELETE /api/report/:reportId` - deletes a report
