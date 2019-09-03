### `Users`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| id            | integer       | not null, primary key |
| username      | string      |   not null, indexed, unique |
| email | string      |  not null, indexed, unique |
| password_digest | string      |  not null, unique |
| session_token | string      |  not null, indexed, unique |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null|
* associations: `has_many :products`, `has_many :reviews`, `has_one :cart`
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

### `Products`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| id            | integer       | not null, primary key |
| title      | string      |   not null, indexed|
| description | string      |  not null, indexed, unique |
| price | decimal      |  not null |
| seller_id | integer      |  not null, indexed, foreign_key |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null|
* associations: `belongs_to :seller`, `belongs_to :cart`, `has_many :reviews`
* index on `title`
* index on `description`
* index on `seller_id`

### `Reviews`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| id            | integer       | not null, primary key |
| review_title           | string       | not null |
| review_body            | string       | not null |
| review_rating            | integer       | not null |
| author_id      | integer      |   not null, indexed, foreign_key|
| product_id | integer      |  not null, indexed, foreign_key |
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null|
* associations: `belongs_to :author`, `belongs_to :product`
* index on `[:author_id, :prodcut_id] unique: true`

### `Carts`
| column name       | data type | details  |
| :------------- |:-------------:| :-----|
| id            | integer       | not null, primary key |
| user_id      | integer      |   not null, indexed, foreign_key|
| created_at | datetime      |  not null |
| updated_at | datetime      |  not null|

* associations: `has_many :products`, `belongs_to :user`
* index on `user_id`