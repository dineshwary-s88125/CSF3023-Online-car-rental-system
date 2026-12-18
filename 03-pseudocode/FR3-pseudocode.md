# FR3: Make and Cancel a Booking

```
START
IF customer is not logged in THEN
    DISPLAY "Please Log In First"
ELSE
    DISPLAY "1. Make Booking"
    DISPLAY "2. Cancel Booking"
    INPUT choice

    IF choice = 1 THEN
        INPUT selected_car
        INPUT pickup_date
        INPUT return_date
        IF return_date <= pickup_date THEN
            DISPLAY "Return date must be after pickup date"
        ELSE
            CHECK car availability
            IF car is available THEN
                CONFIRM booking
                SAVE booking details
                DISPLAY "Booking Successful"
            ELSE
                DISPLAY "Car is Already Booked"
            END IF
        END IF
    ELSE IF choice = 2 THEN
        INPUT booking_id
        CHECK booking details
        IF booking exists AND booking status is not "Cancelled" THEN
            IF current_date < pickup_date THEN
                CANCEL booking
                UPDATE car availability
                DISPLAY "Booking Cancelled Successfully"
            ELSE
                DISPLAY "Cancellation Not Allowed"
            END IF
        ELSE
            DISPLAY "Booking Not Found or Already Cancelled"
        END IF
    ELSE
        DISPLAY "Invalid Choice"
    END IF
END IF
END
```
