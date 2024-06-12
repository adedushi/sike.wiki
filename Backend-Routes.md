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

### `cart_items`
* `GET /api/cart_items` - Return a cart with products
* `GET /api/cart_items/:id` - Return a product in cart
* `POST /api/cart_items` - Add a product to cart
* `PATCH /api/cart_items/:id` - Update quantity or size of a product in cart
* `PATCH /api/cart_items/checkout` - Remove all products from a user's cart after checkout
* `DELETE /api/cart_items/:id` - Remove a product from cart

### `orders`
* `GET /api/orders/:id` - Return an order
* `POST /api/orders` - Create a new order

### `order_items`
* `GET /api/order_items` - Return all products a user has ordered

### `favorites`
* `POST /api/favorites` - Favorite a product
* `DELETE /api/likes/:id` - Remove a favorite

### `reviews`
* `POST /api/reviews` - Create a new review