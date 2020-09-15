```
{
  entities: {
    users: {
      1: {
        id: 1
        username: 'zesstysauce'
        email: 'zess@gmail.com'
        currentReservations: [1,3]
        restaurantsOwned: [2]
        authoredReviews: [3]
      },
      2: {
        id: 2
        username: 'azessar'
        email: 'andrew@northwestern.edu'
        currentReservations: [2]
        restaurantsOwned: [1]
        authoredReviews: [1]
      }
    },
    restaurants: {
      1: {
        id: 1
        name: 'Big Zess's House of Meat'
        owner_id: 1
        cuisine: 'steakhouse'
        price: '$$$'
        description: 'New vegan menu.'
        city: 'Chicago'
        state: 'IL'
      },
      2: {
        id: 2
        name: 'Just Spumoni'
        owner_id: 1
        cuisine: 'Italian'
        price: '$$'
        description: 'We literally only serve spumoni.'
        city: 'Chicago'
        state: 'IL'
      }
    },
   reservations: {
      1: {
        id: 1
        user_id: 3
        restaurant_id: 2
        date: '2020-02-15T00:00:00Z'
        time: '19:45:00.000Z'
        party_size: 2
        requests: 'Severe spumoni allergy'
      }
    },
    reviews: {
      1: {
        id: 1
        user_id: 3
        restaurant_id: 2
        reservation_id: 1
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