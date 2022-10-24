Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: phoebe
      },
      2: {
        id: 2,
        username: ross
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: central perk
      },
      2: {
        id: 2,
        name: jean-georges
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1
      }
    },
    reports: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
        reservationId: 1
      }
    },
  },
  session: { currentUserId: 1 },
  errors: {
    login: ["Incorrect password"],
  }
}
```