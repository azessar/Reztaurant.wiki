# Backend Routes

## HTML

* GET / StaticPagesController#root

## API Endpoints

### users

* GET /api/users/:id - displays user's reservations and account info (or restaurants owned depending on account type)
* POST /api/users - create an account
* PATCH /api/users/:id - edit user info (like address, name, location, etc.)

### session

* POST /api/session - login
* DELETE /api/session - logout

### restaurants

* GET /api/restaurants - displays relevant restaurants from a filtered search
* GET /api/restaurants/:id - displays restaurant
* POST /api/restaurants - creates restaurant (bonus)
* PATCH /api/restaurants/:id - edits restaurant (bonus)
* DELETE /api/restaurants/:id - removes restaurant (bonus)

### reservations

* POST /api/reservations - creates reservation
* PATCH /api/reservations/:id - edits reservation
* DELETE /api/reservations/:id - cancels reservation
* GET /api/restaurants/:id/reservations - displays a restaurant's booked reservations (bonus, for owners)

### reviews

* POST /api/reviews - creates review
* PATCH /api/reviews/:id - edits review
* DELETE /api/reviews/:id - deletes review
* GET /api/restaurants/:id/reviews - shows a restaurant's reviews