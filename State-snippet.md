# Sample State

```js 
{
  entities: {
    tabs: {
      1: {
        id: 1,
        name: "night out with boys",
        restaurantId: 14, 
        total: 100,
        lenderId: 4,
        group_id: 2,
        settled: false
      },
      2: {
        id: 2,
        name: "K-town",
        restaurantId: 14, 
        total: 60,
        lenderId: 1,
        settled: true
      },
      3: {
        id: 3,
        name: "The Australian",
        restaurantId: 1, 
        total: 25,
        lenderId: 3,
        settled: false
      }
    },
    users: {
      1: {
        id: 1,
        username: "ZackSyed"
      },
      2: {
        id: 2,
        username: "beerBelly",
        email: 'payme@gmail.com'
      }
    },
    restaurants: {
      1: {
        id: 1,
        name: "The Australian"
        latitude: '40.750995499999995',
        longitude: '-73.9884321'
      },
      14: {
        id: 14,
        name: "K-town"
        latitude: '40.74750080613109',
        longitude: '-73.98688495159149'
      }
    },
    friends: {
      1: {
        id: 1,
        friend_id: [5, 14, 7],
        user_id: 1,
        accepted: 'false'
      }
    },
    groups: {
      1: {
        id: 1,
        group_name: "A/a crew"
        participant_id: [1, 4, 6]
      },
      2: {
        id: 2,
        group_name: "Fantasy league"
        participant_id: [10, 25, 2]
      }
    },
    comments: {
      1: {
        id: 1,
        tab_id: 2,
        body: 'Wow that was expensive',
        commenter_id: 3
      }
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    groupForm: ["need more than one user to create group"],
  },
  session: { currentUserId: 1 }
}
```