# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` -returns the user information for displayed reviews
* `POST /api/users` -sign up
### `session`
* `POST /api/session` -log in
* `DELETE /api/session` -log out
### `businesses`
* `GET /api/businesses` -returns relevant businesses (filtered by data / params)
* `GET /api/businesses/:id` - returns a business
### `reviews`
* `GET /api/reviews/:business_id`  -returns reviews for specific business (filtered by data/params)
* `GET /api/reviews/:business_id/:id`  -returns a review
* `POST /api/reviews/:business_id`  -creates a review
* `PATCH /api/reviews/:business_id/:id`  -edit a review
* `DELETE /api/reviews/:business_id/:id`  -remove a review
### `likes`
* `POST /api/reviews/:review_id/likes`  -sets a review to useful, funny or helpful
* `DELETE /api/reviews/:review_id/likes`  -removes reaction tag from review
