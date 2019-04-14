# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users
* GET /api/users/:id/profile - sends users to their profile

* POST /api/users - sign up
### session
* POST /api/session - log in

* DELETE /api/session - log out

### products
* GET /api/products - products home page

* GET /api/products/:id - returns product details/show page

### reviews
* GET /api/products/reviews - gets all reviews 

* GET /api/products/reviews/:id - gets a review

* POST /api/products/:id/reviews - posts review for a product

* DELETE /api/products/:id/reviews - delete review 

* PATCH /api/products/:id/reviews/:id - edit review 

### category
* GET /api/category - gets all categories 

### brands
* GET /api/brands - gets all brands


