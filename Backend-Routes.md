# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `POST /api/users` - user sign up
- `GET /api/users/:id` - show's user's profile page

### `session`
- `POST /api/session` - log in user
- `DELETE /api/session` - log out user

### `products`
- `GET /api/products` - display all of the products in the database
- `GET /api/categories/:category_id/products` - display all the products for the specified category
- `GET /api/categories/:category_id/products/:id` - display the product with the given id
- `GET /api/products/{search_input} - `displays all the products that match the search input

### `cart`
- `GET /api/cart` - display everything in the current user's cart
- `PATCH /api/cart/:id` - current user can update a product in their cart
- `DELETE /api/cart/:id` - current user can remove a product from their cart

### `reviews`
- `GET /api/products/:product_id/reviews` - display all of the reviews for the product with the given id
- `POST /api/products/:product_id/reviews` - current user can create a review for the product with the given id
- `PATCH /api/products/:product_id/reviews/:id` - current user can edit their own review for the product with the given id
- `DELETE /api/products/:product_id/reviews/:id` - current user can delete their own review for the product with the given id

### `favorites`
- `GET /api/favorites` - show's the current user's favorites list
- `POST /api/favorites` - current user can add a product to their favorite's list
- `DELETE /api/favorites/:id` - current user can remove a product from their favorite's list