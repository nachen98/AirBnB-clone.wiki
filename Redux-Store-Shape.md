store = {
  session: {},
  spots: {
    allSpots: {
      [spotId]: {
        spotData
      }
    },
    singleSpot: {
      spotData,
      SpotImages: [imagesData],
      Owner: {
        ownerData
      }
    }
  },
  bookings: {
    user: {
      [bookingId]: {
        bookingData,
        Spot: {
          spotData,
        }
      }
    },
    spot: {
      [bookingId]: {
        bookingData
      }
    }
  }
};