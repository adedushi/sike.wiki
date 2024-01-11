# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `POST /api/users` - Create a new user
* `GET /api/users/:id` - Return a user
* `PATCH /api/users/:id` - Update an existing user

### `session`
* `GET /api/session` - Restore session
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `products`
* `GET /api/products` - Returns all products to apply filters
* `GET /api/products/:id` - Returns a product
* `POST /api/products` - Create a new product
* `PATCH /api/products/:id` - Update an existing product

### `favorites`
* `POST /api/favorites` - Favorite a product
* `DELETE /api/likes/:id` - Remove a favorite

### `reviews`
* `POST /api/reviews` - Create a new review