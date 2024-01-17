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
* `has_one cart`

## `options`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `product_id` | integer   | not null, indexed, foreign key |
| `size`       | float     | not null                       |
| `stock`      | integer   | not null                       |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `product_id, unique: true`
* `product_id` references `product`
* `belongs_to product`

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
* `has_many options`
* `has_many reviews`

## `favorites`
| column name  | data type | details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key          |
| `user_id`    | integer   | not null, indexed, foreign key |
| `option_id`  | integer   | not null, indexed, foreign key |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index on `[:user_id, :item_id], unique: true`
* `user_id` references `users`
* `option_id` references `options`
* `belongs_to user`
* `belongs_to inventory`

## `carts`
| column name     | data type | details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key          |
| `options_id`    | integer   | not null, indexed, foreign key |
| `quantity`      | integer   | not null                       |
| `user_id`       | integer   | indexed, foreign key, unique   |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index on `options_id, unique: true`
* index on `user_id, unique: true`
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