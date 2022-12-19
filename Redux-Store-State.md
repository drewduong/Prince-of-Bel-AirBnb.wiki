
***
store = {
  session: {},
  spots: {
    singleSpot: {
      spotData, 
      SpotImages: [imagesData],
      Owner: {
       ownerData,
       },
    },
    allSpots: {
      [spotId] : {
        spotData,
      },
  },
  reviews: {
    spotReviews: {
      [reviewId]: {
        reviewData,
        User: {
        userData,
        },
        ReviewImages: [imagesData],
      },
    },
    userReviews: {
      [reviewId]: {
        reviewData,
        User: {
          userData,
        },
        Spot: {
          spotData,
        }
        ReviewImages: [imagesData],
      },
   }