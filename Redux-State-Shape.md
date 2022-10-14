```js
store = {
  session: {},
  spots: {
    // Notice there are two slices of state within spots. This is to handle your two different routes for getting a spot.
    // Refer to your API Docs to get more information.
    allSpots: {
      [spotId]: {
          id,
          ownerId,
          address,
          city,
          state,
          country,
          lat,
          lng,
          name,
          description,
          price,
          createdAt,
          updatedAt,
          avgRating,
          previewImage
      },
    },
    // Notice singleSpot has more data that the allSpots slice. Review your API Docs for more information.
    singleSpot: {
       id,
       ownerId,
       address,
       city,
       state,
       country,
       lat,
       lng,
       name,
       description,
       price,
       createdAt,
       updatedAt,
       numReviews,
       avgStarRating,
       SpotImages: [ {
          id,
          url,
          preview,
        },
        {
          id,
          url,
          preview
        }],
      Owner: {
         id,
         firstName,
         lastName,
      },
    },
  },
  // Again the idea here is two have separate slices for the different data responses you receive from your routes.
  // For example, you could use each of these slices specifically for the component you are dealing with on the frontend.
  reviews: {
    // When on a single spot, use the spot slice.
    spot: {
      [reviewId]: {
         id,
         userId,
         spotId,
         review,
         stars,
         createdAt,
         updatedAt,
         User: {
             id,
             firstName,
             lastName
        },
         ReviewImages: [{
             id, 
             url
        }],
      },
    },
    // When on the user's reviews, use the user slice.
    user: {
      [reviewId]: {
          id,
          userId,
          spotId,
          review,
          stars,
          createdAt,
          updatedAt,
          User: {
             id,
             firstName,
             lastName
        },
          Spot: {
             id,
             ownerId,
             address,
             city,
             state,
             country,
             lat,
             lng,
             name,
             price,
             previewImage
        },
          ReviewImages: [ {
             id,
             url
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