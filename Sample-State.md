```javascript
{
  entities: {

    users: {
      1: {
        email: airbender@yahoo.com,
        first_name: "Aang",
        last_name: "Airbender"
      },

      2: {
        email: firenation@gmail.com,
        first_name: "Zuko",
        last_name: "Firebender"
      }
    },

    products: {
      227: {
        id: 227,
        name: "G. Loomis E6X Spinning Rod",
        price: 230.99,
        quantity: 15,
        rating: 4.2,
        description: "A fishing rod that is lightweight and easy to use. Excellent for jigs, worms and dropshots.",
        category_id: 1,
        seller_id: 26,
        reviews: [4, 22, 7, 99]
      }, 

      115: {
        id: 115,
        name: "Ascend Orion 2-Person Backpacking Tent",
        price: 70,
        quantity: 10,
        rating: 3.5,
        description: "Ascend Orion tent is lightweight, easy to carry, and easy to set up.",
        category_id: 2,
        seller_id: 32
        reviews: [15, 28, 57, 31]
      } 
    },

    reviews: {
      10: {
        id: 10,
        product_id: 54,
        reviewer_id: 108,
        rating: 4,
        review: "This fishing lure was amazing for fishing!"
      },

      205: {
        id: 205,
        product_id: 115,
        reviewer_id: 172,
        rating: 2,
        review: "These boots were not comfortable at all!"
      }
    },

    categories: {
      1: {
        id: 1,
        name: "Fishing"
      },

      4: {
        id: 4,
        name: "Clothing"
      }
    },

    cartItems: {
      1: {
        id: 1,
        product_id: 92,
        quantity: 3
      },

      2: {
        id: 2,
        product_id: 107,
        quantity: 1
      }
    },

    favorites: {
      4: {
        id: 4,
        favorite_product_id: 106,
        favorite_user_id: 20,
      },

      10: {
        id: 10,
        favorite_product_id: 222,
        favorite_user_id: 701
      }
    }

  },

  session: { currentUserId: 52 },

  ui: { modal: true/false },

  errors: {
    login: ["You have entered in an invalid email and/or password. Please try again."],
    signupForm: ["Please fill out the form completely!"],
    cart: ["This item is currently out of stock.", "Your cart is currently empty!"],
  }
}

```