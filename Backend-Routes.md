# Backend Routes

## HTML

***

-GET / StaticPagesController#root

## API Endpoints

***

### users
-GET /api/users/:id/profile - sends users to their profile

-POST /api/users - sign up
### session
-POST /api/session - log in

-DELETE /api/session - log out

### products
-GET /api/products - products home page

-GET /api/products/:id - returns product details/show page

### reviews
-POST /api/products/:id/review - posts review for a product

-DELETE /api/products/:id/review - delete review 

-PATCH /api/products/:id/review/:id - edit review 