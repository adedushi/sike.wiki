Tables
Names of Columns and data types
Validations and indices
Standard vs. Joins Tables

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
* `has_many products through `
* `has_one cart`

## `inventories`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `product_id` | integer   | not null, indexed, foreign key |
| `size`       | float     | not null                       |
| `stock`      | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `product_id, unique: true`
* index on `session_token, unique: true`
* `product_id` references `product`
* `belongs_to product`

## `products`
| column name   | data type | details               |
|---------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null              |
| `description` | text      | not null              |
| `price`       | float     | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* `has_many inventories`
* `has_many reviews`

## `favorites`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `item_id`    | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[:user_id, :item_id], unique: true`
* `user_id` references `users`
* `item_id` references `inventories`
* `belongs_to user`
* `belongs_to inventory`

## `carts`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `item_id`       | integer   | not null, indexed, foreign key |
| `quantity`      | integer   | not null                       |
| `user_id`       | integer   | indexed, foreign key, unique   |
| `session_token` | integer   | not null, indexed, unique      |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `item_id, unique: true`
* index on `user_id, unique: true`
* index on `session_token, unique: true`
* `item_id` references `inventories`
* `user_id` references `users`
* `belongs_to inventory`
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
| `user_size`       | float     |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index on `user_id, unique: true`
* index on `product_id, unique: true`
* `user_id` references `users`
* `product_id` references `products`
* `belongs_to user`
* `belongs_to product`