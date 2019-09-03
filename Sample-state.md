```Javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'leo378',
        email: 'leo378@gmail.com',
        sellerProductIds: [1]
      },
      2: {
        id: 2,
        username: 'coletteArcand19',
        email: 'colette378@gmail.com',
        sellerProductIds: [2]
    },
    products: {
      1: {
        id: 1,
        title: 'gold necklace',
        description: 'Brazilian gold necklace',
        price: 378.00,
        sellerId: 1
      },
      2: {
        id: 2,
        title: 'gold bracelet',
        description: 'Brazilian gold bracelet',
        price: 280.00,
        sellerId: 2
    },
    productReviews: {
      1: {
        id: 1,
        review_title: 'I love it!'
        review_body: 'This Brazilian necklace is one of my fav purchases from this site',
        review_rating: 5,
        authorId: 2,
        productId: 1
      },
      2: {
        id: 2,
        review_title: 'Fantastic!'
        review_body: 'love love love! if this was a bit thinner, it would be even more perfect',
        review_rating: 4.5,
        authorId: 1,
        productId: 2
      },
    },
    carts: {
      1: {
        id: 1,
        user_id: 2
      },
      2: {
        id: 2,
        user_id: 1
      },
    }
  },
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"],
    reviewForm: ["Review body and/or rating cannot be blank"],
    productForm: ["Please fill out all product details"]
  },
  session: { currentUserId: 1 }
}
```