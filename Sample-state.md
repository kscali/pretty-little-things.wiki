{

  entities: {

    products: {

      1: {

        id: 1,

        brand: "LANEIGE",

        description: "Lip Glowy Balm,

        price: 15.00,

        category: "Lips"

      },

      2: {

        id: 2

        brand: "DRYBAR",

        description: "Flat iron",

        price: 150.00,

        category: "Hair"

      },

      3: {

       id: 3

        brand: "PATRICK TA",

        description: "Highlighting Mist",

        price: 150.00,

        category: "Hair"

      }

    },

    users: {

      1: {

        id: 1,

        username: "Hello",

        reviewId: [1],
        },

      2: {

        id: 2,

        username: "sassy_face",

        reviewId: []

      }

    },

   reviews: {

     1: {

       id: 1,

       body: "I love this lip balm",

       userId: 1,

       productId: 1

     }

   } 

  },

  ui: {

    loading: true/false

  },

  errors: {

    login: ["Incorrect username/password combination"],

  },

  session: { currentUserId: 1 }

}

