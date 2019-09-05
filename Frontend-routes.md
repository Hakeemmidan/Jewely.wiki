## Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`

* `/products`
  * `ProductsIndex`
    * `ProductsIndexItem`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/users/:userId`
  * `ProfileComponent`
    * `FavoriteItemsIndex`
      * `FavoriteItemsItem`
    * `StoreItemsIndex`
      * `StoreItemsItem`
* `/sell`
  * `sellForm`
* `/products/new`
  * `ProductForm`
* `/Products/:productId`
  * `ProductShow`
* `/Products/:productId/edit`
  * `ProductForm`