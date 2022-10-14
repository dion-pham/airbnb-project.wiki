```js
store = {
  session: {},
  Spots: {
    allSpots: {
      [spotId]: {
      "ownerId": ,
      "address":,
      "city":,
      "state":,
      "country":,
      "lat":,
      "lng":,
      "name":,
      "description":,
      "price":,
      "createdAt":,
      "updatedAt":,
      "avgRating":,
      "previewImage":
    },
    singleSpot: {
      "ownerId": ,
      "address":,
      "city":,
      "state":,
      "country":,
      "lat":,
      "lng":,
      "name":,
      "description":,
      "price":,
      "createdAt":,
      "updatedAt":,
      "numReviews":,
      "previewImage":,
      "avgStarRating":
      SpotImages: [ 
   {
      "id":,
      "url":,
      "preview":,
    },
    {
      "id":,
      "url":,
      "preview":
    }],
      Owner: {
           "id": ,
    "firstName": ,
    "lastName": 
      },
    },
  },
  reviews: {
    spot: {
      [reviewId]: {
       "id": 1,
      "userId": 1,
      "spotId": 1,
      "review": "This was an awesome spot!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
        User: {
          "id": 1,
        "firstName": "John",
        "lastName": "Smith"
        },
        ReviewImages: [  {
          "id": 1,
          "url": "image url"
        }],
      },
    },
    user: {
      [reviewId]: {
        "id": 1,
      "userId": 1,
      "spotId": 1,
      "review": "This was an awesome spot!",
      "stars": 5,
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36" ,
        User: {
         "id": 1,
        "firstName": "John",
        "lastName": "Smith"
        },
        Spot: {
          spotData,
        },
        ReviewImages: [  {
          "id": 1,
          "url": "image url"
        }],
      },
    },
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        },
      },
    },
    // Note here that your responses can actually be different here as well.
    // HINT: What information should you see if you own this spot? (Refer to API Docs).
    spot: {
      [bookingId]: {
        bookingData,
      },
    },
  },
};
```