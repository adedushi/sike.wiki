## `users`
| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many favorites`
* `has_many reviews`
* `has_many orders`
* `has_many order_items`
* `has_many cart_items`

## `products`
| column name      | data type | details                   |
|------------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `name`           | string    | not null                  |
| `subtitle`       | string    | not null                  |
| `description`    | text      | not null                  |
| `list_price`     | float     | not null                  |
| `sale_price`     | float     |                           |
| `article_number` | string    | not null, indexed, unique |
| `division`       | string    | not null                  |
| `category`       | string    | not null                  |
| `sub_category`   | string    | not null                  |
| `created_at`     | datetime  | not null                  |
| `updated_at`     | datetime  | not null                  |

* index on `article_number, unique: true`
* `has_many cart_items`
* `has_many order_items`
* `has_many reviews`
* `has_many favorites`
* `has_many_attached photos`

## `orders`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `subtotal`   | float     | not null                       |
| `shipping`   | float     | not null                       |
| `total`      | float     | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `user_id, unique: true`
* `user_id` references `users`
* `belongs_to user`
* `has_many order_items`

## `order_items`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `order_id`   | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `size`       | string    | not null                       |
| `quantity`   | integer   | not null                       |
| `price`      | float     | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `order_id, unique: true`
* index on `product_id, unique: true`
* `order_id` references `orders`
* `product_id` references `products`
* `belongs_to order`
* `belongs_to product`

## `favorites`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `product_id` | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[:user_id, :product_id], unique: true`
* `user_id` references `users`
* `product_id` references `products`
* `belongs_to user`
* `belongs_to product`

## `cart_items`
| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `product_id`  | integer   | not null, indexed, foreign key |
| `size`        | string    | not null                       |
| `quantity`    | integer   | not null                       |
| `user_id`     | integer   | not null, indexed, foreign key |
| `checked_out` | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `product_id, unique: true`
* index on `user_id, unique: true`
* `product_id` references `products`
* `user_id` references `users`
* `belongs_to product`
* `belongs_to user`


## `reviews`
| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `product_id`      | integer   | not null, indexed, foreign key |
| `rating`          | integer   | not null                       |
| `review`          | text      | not null                       |
| `review_title`    | string    |                                |
| `product_fit`     | string    | not null                       |
| `product_comfort` | string    | not null                       |
| `recommended`     | boolean   | not null                       |
| `user_size`       | string    |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id, unique: true`
* index on `product_id, unique: true`
* `user_id` references `users`
* `product_id` references `products`
* `belongs_to user`
* `belongs_to product`