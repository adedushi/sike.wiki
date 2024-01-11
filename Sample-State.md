```js
{
  session: { currentUserId: 1 },
  entities: {
    users: {
      1: {
        id: 1,
        email: "michael@jordan.com",
        firstName: "Michael",
        lastName: "Jordan"
      },
      2: {
        id: 2,
        email: "lebron@james.com",
        firstName: "LeBron",
        lastName: "James"
      }
    },
    options: {
      1: {
        id: 1,
        size: 10.5,
        stock: 50,
        productId: 1
      },
      2: {
        id: 2,
        size: 9.0,
        stock: 30,
        productId: 2
      }
    },
    products: {
      1: {
        id: 1,
        name: "Running Shoes",
        description: "Comfortable running shoes",
        price: 79.99,
        gender: "Male"
      },
      2: {
        id: 2,
        name: "Sneakers",
        description: "Stylish sneakers",
        price: 59.99,
        gender: "Female"
      }
    },
    favorites: {
      1: {
        id: 1,
        userId: 1,
        optionId: 1
      },
      2: {
        id: 2,
        userId: 2,
        optionId: 2
      }
    },
    carts: {
      1: {
        id: 1,
        optionsId: 1,
        quantity: 2,
        userId: 1,
      },
      2: {
        id: 2,
        optionsId: 2,
        quantity: 1,
        userId: 2,
      }
    },
    reviews: {
      1: {
        id: 1,
        userId: 1,
        productId: 1,
        rating: 4,
        review: "Good shoes",
        reviewTitle: "",
        productFit: "Runs Small",
        productComfort: "Very Comfortable",
        recommended: true,
        userSize: 10.5
      },
      2: {
        id: 2,
        userId: 2,
        productId: 2,
        rating: 5,
        review: "Love them",
        reviewTitle: "Stylish",
        productFit: "True to Size",
        productComfort: "Average",
        recommended: true,
        userSize: null
      }
    }
  },
  ui: {
    modalOpen: true
  },
  errors: {
    userErrors: [],
    sessionErrors: [],
    postErrors: []
  }
}
```