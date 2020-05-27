
```
{
  entities: {
    businesses: {
      1: {
        id: 1,
        name: "Chef C's Pizza",
        price_range: "$",
        address: "95-15 Main Road, Queens NY 11414",
        longitude: 40.66,
        latitude: 73.84,
        phone_number: "718-555-6556",
        hours: "Monday-Friday: 10am-8pm, Saturday-Sunday: 10am-5pm",
        website: "chefcspizza.net"
      },
       2: {
        id: 2,
        name: "Bambino's Ristorante",
        price_range: "$$$$",
        address: "420 Park Ave, Manhattan NY 10017",
        longitude: 40.75,
        latitude: 73.96,
        phone_number: "212-555-8546",
        hours: "Monday-Saturday: 11am-12am, Sunday: Closed",
        website: "bambinosristoranteyum.com"
      },
       3: {
        id: 3,
        name: "Nobunaga Sushi",
        price_range: "$$$",
        address: "134-14 75th lane, Flavortown NY 10420",
        longitude: 43.45,
        latitude: 75.56,
        phone_number: "646-555-6946",
        hours: "Monday-Sunday: 11am-9pm,
        website: "greatnobunagasushi.com"
      }
    },
    users: {
      18: {
        id: 18,
        fname: "Jonny",
        lname: "Appleseed",
        zipcode: "11418",
        authoredReviews: [4]     
      },
      84: {
        id: 84,
        fname: "Steve",
        lname: "Austin",
        zipcode: "10084",
        authoredReviews: [5]   
      }
    },
    reviews: {
      4: {
        id: 4,
        body: "the food was scrumptious",
        rating: 4.3,
        author_id: "18",
        business_id: "3",     
      },
     5: {
        id: 5,
        body: "not even authentic Italian cuisine :(",
        rating: 2.0,
        author_id: "84",
        business_id: "2",     
      },
    },

  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body cannot be blank"],
  },
  session: { currentUserId: 42 
}
