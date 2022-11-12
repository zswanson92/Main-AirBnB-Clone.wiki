* store = {
*   session: {},
*   allSpots: {
*     [spotId]: {
*       spotData
*     }
*   },
*   singleSpot: {
*     spotData,
*     spotImages: [imageURLs],
*     owner: {
*       ownerData
*     }
*   },
*   spotReviews: {
*     [reviewId]: {
*       reviewData
*     },
*     user: {
*       userData
*     },
*     reviewImages: [reviewURLs]
*   },
*   userReviews: {
*     [reviewId]:{
*       reviewData,
*       userData
*     },
*     spot: {
*       spotData
*     },
*     reviewImage: [reviewURLs]
*   }
* }
