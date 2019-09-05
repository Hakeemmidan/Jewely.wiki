## Frontend Routes

Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components between `NavBar` and `Footer`

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/products`
  * `ProductsIndex`
    * `ProductsIndexItem`
* `/users/:userId`
  * `ProfileComponent`
    * `FavoriteItemsIndex`
      * `FavoriteItemsItem`
* `/sell`
  * `sellForm`
* `/products/new`
  * `ProductForm`
* `/Products/:productId`
  * `ProductShow`
* `/Products/:productId/edit`
  * `ProductForm`
* 