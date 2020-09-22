Components:

* ```Root```
  * ```App```
    * ```NavBar```
    * ```Main Component```
    * ```Footer```

These routes will render between NavBar and Footer:

* ```/```
  * Splash page
    * LocationDropdown
    * SessionNav
    * ReservationSearch
    * CategorizedSuggestions
* ```/login```
  * LoginForm
* ```/signup```
  * SignupForm

* ```/restaurants``` -- filtered search results
  * FilteredRestaurantIndex

* ```/restaurants/:restaurantId```
  * RestaurantProfile
  * ReservationsForm
  * ReviewsIndex
  * ReviewsForm

* ```/users/:userId```
  * PreviousReservations
  * CurrentReservation
