# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users - displays user's reservations and account info (or restaurants owned depending on account type)
* POST /api/users - create an account
* PATCH /api/users/:id - edit user info (like address, name, location, etc.)

### session

* POST /api/session - login
* DELETE /api/session - logout

### restaurants

* GET /api/restaurants - displays relevant restaurants from a search, filtered by relevant preferences
* GET /api/restaurants/:id - displays restaurant
* POST /api/restaurants - creates restaurant
* PATCH /api/restaurants/:id - edits restaurant
* DELETE /api/restaurants/:id - removes restaurant

### reservations

* POST /api/reservations - creates reservation
* PATCH /api/reservations/:id - edits reservation
* DELETE /api/reservations/:id - cancels reservation
* GET /api/users/:id/reservations - shows a user's reservations
* GET /api/restaurants/:id/reservations - shows a restaurant's reservations

### reviews

* POST /api/reviews - creates review
* PATCH /api/reviews/:id - edits review
* DELETE /api/reviews/:id - cancels review
* GET /api/restaurants/:id/reviews - shows a restaurant's reviews