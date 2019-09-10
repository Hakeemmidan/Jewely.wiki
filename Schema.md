### `users`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| `id`            | integer       | not null, primary key |
| `username`      | string      |   not null, indexed, unique |
| `email` | string      |  not null, indexed, unique |
| `password_digest` | string      |  not null |
| `session_token` | string      |  not null, indexed, unique |
| `created_at` | datetime      |  not null |
| `updated_at` | datetime      |  not null|
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* associations: `has_many :products`, `has_many :reviews`, `has_one :cart`

### `products`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| `id`            | integer       | not null, primary key |
| `title`      | string      |   not null, indexed|
| `description` | text      |  not null, indexed |
| `price` | decimal      |  not null, precision: 15, scale: 2 |
| `quantity` | integer      |  not null |
| `seller_id` | integer      |  not null, indexed, foreign_key |
| `cart_id` | integer      |  not null, indexed, foreign_key |
| `review_id` | integer      |  not null, indexed, foreign_key |
| `created_at` | datetime      |  not null |
| `updated_at` | datetime      |  not null|
* `seller_id` references `users`
* `cart_id` references `cart`
* `review_id` references `reviews`
* index on `title`
* index on `description`
* index on `seller_id`
* index on `cart_id`
* index on `review_id`
* precision and scale on `price` 
  * precision limits total number of digits to 15 (including decimals)
  * scale limits total number of decimals to 2
  * Maximum price for product is $9,999,999,999,999.99

* associations: `belongs_to :seller`, `belongs_to :cart`, `has_many :reviews`

### `reviews`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| `id`            | integer       | not null, primary key |
| `title`           | string       | not null |
| `body`            | text       | not null |
| `rating`            | decimal       | not null, precision: 2, scale: 1 |
| `author_id`      | integer      |   not null, indexed, foreign_key|
| `product_id` | integer      |  not null, indexed, foreign_key |
| `created_at` | datetime      |  not null |
| `updated_at` | datetime      |  not null|
* `author_id`references `users`
* `product_id` references `products`
* index on `[:author_id, :product_id] unique: true`
* precision and scale on `rating`
  * precision limits total number of digits to 2 (including decimals)
  * scale limits total number of decimals to 1
  * Maximum rating for a product is 5.0
    * Maximum numericality is done on the model validations level 
* associations: `belongs_to :author`, `belongs_to :product`


### `carts`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| `id`            | integer       | not null, primary key |
| `user_id`      | integer      |   not null, indexed, foreign_key|
| `created_at` | datetime      |  not null |
| `updated_at` | datetime      |  not null|
* `user_id` references `users`
* index on `user_id`
* associations: `has_many :products`, `belongs_to :user`
