All API Endpoints 

### Books
* GET /books?sort=top-rated
* GET /books?sort=most-popular
* GET /books?category=Romance ✅
* GET /books?search=something
* GET /books/:bookId ✅
* GET /books/:bookId/pdf (for downloading and reading online)
* POST /books ✅
* PUT /books/:bookId
* DELETE /books/:bookId

### Categories
* GET /categories ✅
* POST /categories
* PUT /categories/:categoryId
* DELETE /categories/:categoryId

### Reviews
* POST /reviews

### Users
* GET /users/:username/image
* POST /users/:username/add-favourite
* GET /users/me ✅
* PUT /users/me ✅
* POST /users/change-password ✅

### Auth 
* POST /auth/login ✅
* POST /auth/signup ✅