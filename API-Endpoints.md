All API Endpoints sorted after usage in different views

### Home
* GET /books?sort=top-rated

if logged in
* GET /users/:username/image

### Browse
* GET /categories
* GET /books?sort=top-rated or /books?sort=most-popular ???

### Books
* GET /books?sort=most-popular ???
* GET /books?sort=top-rated ???
* GET /books?category=Romance

### Book
* GET /books/:bookId
* GET /books/:bookId/pdf (for downloading and reading online)
* POST /reviews
* GET /reviews/:bookId
* GET /users/:username/image (for icons in reviews)
* POST /users/:username/add-favourite

### LogIn/SignUp
* POST /users/login
* POST /users/signup

### Profile
* GET /users/:username
* PUT /users/:username

### Admin Section
* POST /books
* GET /books or /books?search=something
* POST /categories
* GET /categories
* GET /books?sort=most-popular ???