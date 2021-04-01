## `users`
| **column name**   | **data type** | **details**               |
|-------------------|---------------|---------------------------|
| `id`              | integer       | not null, primary key     |
| `email`           | string        | not null, indexed, unique |
| `password_digest` | string        | not null                  |
| `session_token`   | string        | not null, indexed, unique |
| `first_name`      | string        | not null                  |
| `last_name`       | string        | not null                  |
| `created_at`      | datetime      | not null                  |
| `updated_at`      | datetime      | not null                  |

- index on `email, unique: true`
- index on `session_token, unique: true`
- A user(seller) has many products
- A user has many reviews
- A user has one cart

## `products`
| **column name** | **data type** | **details**              |
|-----------------|---------------|--------------------------|
| `id`            | integer       | not null, primary key    |
| `name`          | string        | not null, indexed        |
| `price`         | integer       | not null                 |
| `quantity`      | integer       | not null                 |
| `rating`        | integer       | not null                 |
| `description`   | text          | not null                 |
| `category_id`   | integer       | not null, indexed, unique|
| `seller_id`     | integer       | not null, indexed, unique|
| `created_at`    | datetime      | not null                 |
| `updated_at`    | datetime      | not null                 |

- index on `name`
- index on `price`
- index on `category_id, unique: true`
- index on `seller_id, unique: true`
- A product belongs to a category
- A product belongs to a user(seller)
- A product has many reviews

## `reviews`
| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `review`        | text          | not null                  |
| `product_id`    | integer       | not null, indexed         |
| `rating`        | integer       | not null, indexed         |
| `reviewer_id`   | integer       | not null, indexed         |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- index on `product_id`
- index on `rating`
- index on `reviewer_id`
- index on `[product_id, reviewer_id] unique: true`
- A review belongs to a user
- A review belongs to a product

## `categories`

| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `name`          | string        | not null              |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

- A category has many products

## `carts`

| **column name** | **data type** | **details**               |
|-----------------|---------------|---------------------------|
| `id`            | integer       | not null, primary key     |
| `user_id`       | integer       | not null, indexed, unique |
| `product_id`    | integer       | not null, indexed, unique |
| `quantity`      | integer       | not null                  |
| `created_at`    | datetime      | not null                  |
| `updated_at`    | datetime      | not null                  |

- index on `user_id, unique: true`
- index on `product_id, unique: true`
- index on `quantity`
- A cart belongs to a user

## `favorites`

| **column name**       | **data type** | **details**               |
|-----------------------|---------------|---------------------------|
| `id`                  | integer       | not null, primary key     |
| `favorite_user_id`    | integer       | not null, indexed, unique |
| `favorite_product_id` | integer       | not null, indexed, unique |
| `created_at`          | datetime      | not null                  |
| `updated_at`          | datetime      | not null                  |

- index on `favorite_user_id, unique: true`
- index on `favorite_product_id, unique: true`
