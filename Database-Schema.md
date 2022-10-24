## Postgres Database Schema

### `users`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`username` | string |
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many reservations`
* `has_many reports`


### `restaurants`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`name` | string | not null, indexed
`description` | text | not null
`location` | string | not null, indexed
`cuisine` | string | not null, indexed
`days_open` | string | not null
`opening_hour` | integer | not null
`closing_hour` | integer | not null
`reservation_interval` | integer | not null
`tables_per_time` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* index on `name`
* index on `location`
* index on `cuisine`
* `has_many reservations`
* `has_many reports`


### `reservations`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`restaurant_id` | integer | not null, indexed, foreign key
`reservation_date_time` | datetime | not null
`party_size` | integer | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* index on `user_id`
* index on `restaurant_id`
* `belongs_to user`
* `belongs_to restaurant`


### `reports`

**column name** | **data type** | **details**
--- | --- | ---
`id` | integer | not null, primary key
`user_id` | integer | not null, indexed, foreign key
`restaurant_id` | integer | not null, indexed, foreign key
`reservation_id` | integer | not null, foreign key
`rating_overall` | integer | not null
`rating_food` | integer | not null
`rating_service` | integer | not null
`rating_ambience` | integer | not null
`review` | text | not null
`created_at` | datetime | not null
`updated_at` | datetime | not null

* `user_id` references `users`
* `restaurant_id` references `restaurants`
* `reservation_date_time_id` references `reservations`
* index on `restaurant_id`
* index on `[:user_id, :reservation_id], unique: true`
* `belongs_to user`
* `belongs_to restaurant`