```
{
  entities: {
    users: {
      1: {
        id: 1
        email: 'zess@gmail.com'
        firstName: 'Andrew'
        lastName: 'Zephyr'
        primaryDiningLocation: 'Chicago'
        prevReservations: [1,3]
        currentReservation: [9]
        restaurantsOwned: [2,7]
        authoredReviews: [3]
      },
      2: {
        id: 2
        email: 'andrew@northwestern.edu'
        firstName: 'Andre'
        lastName: 'Zessberger'
        primaryDiningLocation: 'New York'
        prevReservations: [2]
        currentReservation: []
        restaurantsOwned: [1]
        authoredReviews: [1]
      }
    },
    restaurants: {
      1: {
        id: 1
        name: 'Big Zess's House of Meat'
        cuisine: 'steakhouse'
        price: '$$$'
        description: 'New vegan menu.'
        address: '123 Road St'
        city: 'Chicago'
        state: 'IL'
      },
      2: {
        id: 2
        name: 'Just Spumoni'
        cuisine: 'Italian'
        price: '$$'
        description: 'We literally only serve spumoni.'
        address: '321 Street Rd'
        city: 'Chicago'
        state: 'IL'
      }
    },
   reservations: {
      1: {
        id: 1
        userId: 3
        restaurantId: 2
        date: '2020-02-15T00:00:00Z'
        time: '19:45:00.000Z'
        partySize: 2
        requests: 'Severe spumoni allergy'
      }
    },
    reviews: {
      1: {
        id: 1
        userId: 3
        restaurantId: 2
        reservationId: 1
        review: 'They told me there's no such thing as a spumoni allergy. Suffice to say, I will be spending my future special occasions at Big 
                 Zess's House of Meat instead.'
        rating: 1
      }
    }
  },
  ui: {
    modal: 'change'/'cancel'
  },
  errors: {
    login: ['Username and password do not match.'],
    existingRes: ['You cannot make a reservation with an existing reservation at the same time.']
  },
  session: { currentUserId: 2 }
}

```