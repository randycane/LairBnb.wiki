Welcome to the LairBnb wiki!

A clone of airbnb that is even better than the original. It is utilizing react, redux, express, sequelize, HTML, CSS, in order to make the magic happen. 

Schema: 
![image](https://user-images.githubusercontent.com/92779080/185714586-caac8ec6-9516-4507-8f7b-1609f4a097a4.png)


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