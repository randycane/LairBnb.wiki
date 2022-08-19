Welcome to the LairBnb wiki!

A clone of airbnb that is even better than the original. It is utilizing react, redux, express, sequelize, HTML, CSS, in order to make the magic happen. 

Features List: Spots, Reviews


Redux state shape: 
```js
store = {
    session: {},
    spots: {
        spotId: {
            spotData,
            reviews:{
                reviewId: {
                        reviewData,
                        user: {userData for who reviewed}
                    }
            },
            images: {normalizedImageData}
        },
        optionalOrderedList: []
    }
    bookings: {
        bookingId: {
            bookingData,
            user: {userData of user that booked}.
            spot: {spotData for the booking}
        },
        optionalOrderedList: []
    }
}
```