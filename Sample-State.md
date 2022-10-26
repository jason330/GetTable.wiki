Sample State

```js
{
  entities: {
    users: {
      1: {
        id: 1,
        username: "phoebe",
        email: "p@f.com"
      },
      2: {
        id: 2,
        username: "ross",
        email: "r@f.com"
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "central perk",
        description: "coffee house",
        location: "west village",
        cuisine: "baked goods",
        daysOpen: "SMTWHFA",
        openingHour: 6,
        closingHour: 22,
        reservationInterval: 30,
        tablesPerTime: 5,
        imageUrl: "source.com"
      }
    },
    reservations: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
        reservationDateTime: Oct 29, 2022 11:00 AM,
        partySize: 6
      }
    },
    reports: {
      1: {
        id: 1,
        userId: 1,
        restaurantId: 1,
        reservationId: 1,
        ratingOverall: 5,
        ratingFood: 5,
        ratingService: 4,
        ratingAmbience: 5,
        review: "friendly servers, nice couch"
      }
    },
  },
  session: { currentUserId: 1 },
  errors: {
    login: ["Incorrect password"],
  }
}
```