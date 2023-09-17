All API Endpoints 

### Books
* GET /books?sort=top-rated
* GET /books?sort=most-popular
* GET /books?category=Romance ✅
* GET /books?search=something
* GET /books/:slug ✅
* GET /books/pdf/:filename (for downloading and reading online)
* POST /books ✅
* PUT /books/:slug
* DELETE /books/:slug
* GET /books/images/:filename

### Categories
* GET /categories ✅
* POST /categories
* PUT /categories/:categoryId
* DELETE /categories/:categoryId
* GET /categories/images/:filename

### Reviews
* POST /reviews

### Users
* GET /users/images/:filename
* POST /users/:username/add-favourite
* GET /users/me ✅
* PUT /users/me ✅
* POST /users/change-password ✅

### Auth 
* POST /auth/login ✅
* POST /auth/signup ✅