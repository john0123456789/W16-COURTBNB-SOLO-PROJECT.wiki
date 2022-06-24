```
store = {
    session: {},
    courts: {
        courtId: {
            courtData,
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
            court: {courttData for the booking}
        },
        optionalOrderedList: []
    }
}
```




* notes:
when querying court, include reviews, include images -when the user logs in, hydrate bookings slice of state for that user -an efficient way to add a review for example, would be to create the review in the database, json teh created review to redux, and then just add that one review to the store by repreading the old state at the upper level and the nested levels, and then adding the the new review in the normalized data