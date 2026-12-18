# FR5: Admin Manage Cars and Approve Bookings

```
START
INPUT admin_username
INPUT admin_password

IF admin login is successful THEN
    DISPLAY "1. Add Car"
    DISPLAY "2. Edit Car"
    DISPLAY "3. Remove Car"
    DISPLAY "4. Approve Booking"
    INPUT choice

    IF choice = 1 THEN
        INPUT car_details
        ADD car to system
        DISPLAY "Car Added Successfully"
    ELSE IF choice = 2 THEN
        INPUT car_id
        INPUT updated_details
        UPDATE car details
        DISPLAY "Car Updated Successfully"
    ELSE IF choice = 3 THEN
        INPUT car_id
        REMOVE car from system
        DISPLAY "Car Removed Successfully"
    ELSE IF choice = 4 THEN
        INPUT booking_id
        CHECK booking details
        IF booking is pending THEN
            DISPLAY "1. Approve"
            DISPLAY "2. Reject"
            INPUT decision
            IF decision = 1 THEN
                APPROVE booking
                UPDATE car status to "Rented"
                DISPLAY "Booking Approved"
            ELSE IF decision = 2 THEN
                REJECT booking
                NOTIFY customer
                DISPLAY "Booking Rejected"
            ELSE
                DISPLAY "Invalid Decision"
            END IF
        ELSE
            DISPLAY "Booking Not Found or Not Pending"
        END IF
    ELSE
        DISPLAY "Invalid Choice"
    END IF
ELSE
    DISPLAY "Admin Login Failed"
END IF
END
```
