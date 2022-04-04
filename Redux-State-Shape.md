
```js
state = {
  session: {
    id,
    username,
    email,
    profilePicUrl,
    isActive: True, // default True
  },

  users: {
    id1: {
      id,
      username,
      email,
      profilePicUrl,
      isActive: True,
    },
    id2: {},
    all_users: [id1, id2...]
  },

  reviews: {
    id1:{
      id,
      content,
      rating, // range 0-5
      userId,
      iceCreamId,
    },
    id2:{},
    all_reviews[id1, id2...]
  },

  iceCreams: {
    id1:{
      id,
      flavor,
      category,
      iceCreamPicUrl,
      description
    },
    id2:{},
    all_iceCreams[id1, id2...]
  },

  reviewLikes: {
    id1:{
      reviewId,
      userId
    },
    id2:{},
    all_likes[id1, id2...]
  },

  iceCream_join_shop: {
    id1:{
      id,
      iceCreamId,
      shopId
    },
    id2:{},
    all_iceCream_join_shop[id1, id2...]
  },

  shops: {
    id1:{
      id,
      state,
      city,
      streetName,
      streetNumber,
      postalCode,
      description
    },
      id2:{},
      all_shops[id1, id2...]
  }
};
```
