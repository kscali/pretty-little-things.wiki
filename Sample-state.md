{

  entities: {

    products: {

      1: {

        id: 1,
       
        name: "Major Glow Body Oil",
        
        color: [
          "A Dream - champagne",
          "A Moment - bronze"
        ],
        
        size: "3.4 oz / 100 mL",
        
        price: 52.00,
        
        type: "SKIN",
       
        brandId: 2,
        
        whatItIs: " A luxuriously-scented, pearlescent body oil...",
        
        whatItDoes: "Illuminates the skin...",
       
        whatElseYouNeedToKnow: " This fragrant body oil contains shimmering, multifaceted pearls...",
       
        howToUse: [
          "Spray onto your hands or directly onto the skin, and massage to blend.",
          "Use all over the body for skin that’s moisturized and illuminated with a warm glow.
        ],
        
        ingredients: "Water, Dimethicone, Octyldodecanol"....,
 
        categoryId: 4,
     
        image_url: "...."

      }

    },

    users: {

      1: {

        id: 1,

        firstName: "Kitty",

        lastName: "Sassypants",

        email: "kitty@cats.com"

        },

    },

   reviews: {

     1: {

       id: 1,

       title: "Great",

       body: "I love this lip balm",

       rating: 5,

       userId: 1,

       productId: 1

     }

   },

    brands: {
      1: {

       id: 1

       name: "DRYBAR", 

       categoryId: 1
      
     },

     2: {

      id: 2

      name: "PATRICK TA",

      categoryId: 3
      
    }
   },

   category: {
    
     1: {
       id: 1,

       name: "LIPS",
       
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

