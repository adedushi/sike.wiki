# Backend Routes

## HTML
* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`
* `POST /api/users` - Create a new user
* `GET /api/users/:id` - Return a user
* `GET /api/users/check_email` - Return boolean based on whether the email exists in the database

### `session`
* `GET /api/session` - Restore session
* `POST /api/session` - Log in
* `DELETE /api/session` - Log out

### `products`
* `GET /api/products` - Return all products to apply filters
* `GET /api/products/:id` - Return a product

### `favorites`
* `POST /api/favorites` - Favorite a product
* `DELETE /api/likes/:id` - Remove a favorite

### `carts`
* `GET /api/carts` - Return a cart with products
* `POST /api/carts` - Create a new cart
* `PATCH /api/carts` - Update cart quantity or size
* `DELETE /api/carts` - Delete an existing cart

### `reviews`
* `POST /api/reviews` - Create a new review