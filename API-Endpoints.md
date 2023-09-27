All API Endpoints 

### Books
* GET /books?sort=best-rating ✅
* GET /books?sort=most-popular
* GET /books?category=Romance ✅
* GET /books?search=something ✅
* GET /books/:slug ✅
* GET /books/pdfs/:filename (for downloading and reading online) ✅
* POST /books ✅
* PATCH /books/:slug ✅
* DELETE /books/:slug ✅
* GET /books/images/:filename ✅

### Categories
* GET /categories ✅
* POST /categories ✅
* PATCH /categories/:title ✅
* DELETE /categories/:title ✅
* GET /categories/images/:filename ✅

### Ratings
* POST /ratings ✅
* POST /ratings/:slug ✅

### Users
* GET /users/images/:filename ✅
* GET /users/me/favourites ✅
* POST /users/me/favourites ✅
* DELETE /users/me/favourites/:slug ✅
* GET /users/me ✅
* PATCH /users/me ✅
* POST /users/change-password ✅
* DELETE /users/me ✅

### Auth 
* POST /auth/login ✅
* POST /auth/signup ✅