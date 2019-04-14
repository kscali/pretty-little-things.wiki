## Frontend Routes
-Our components are organized as follows:

* Root
   * App
     * NavBar 
       * (main component goes here)
     * Footer

The following routes, defined in App, will render components between NavBar and Footer.

* /
   * Main home page

* /login
  * SessionForm

* /signup
  * SessionForm

* /products
  * ProductsIndex
  * ProductsIndexItem

* /users/:userId
   * ProfileComponent

*/reviews/new
  * ReviewForm

*/reviews/:reviewId
  * reviewShow

*/reviews/:reviewId/edit
  * ReviewForm

* /category/:categoryType
  * categoryIndex

* /brands/:brandId
  * brandIndexItem