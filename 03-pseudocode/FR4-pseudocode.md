# FR4: Payment Processing

```
START
INPUT booking_id
GET rental_price and rental_days from booking
total_price = rental_price * rental_days
DISPLAY total_price

SET paid = FALSE
SET try_again = TRUE

WHILE paid = FALSE AND try_again = TRUE
    INPUT payment_details
    VALIDATE payment_details
    IF payment_details are valid THEN
        PROCESS payment
        IF payment is successful THEN
            SET paid = TRUE
            DISPLAY "Payment Successful"
            GENERATE receipt
            DISPLAY receipt
        ELSE
            DISPLAY "Payment Failed"
        END IF
    ELSE
        DISPLAY "Invalid Payment Details"
    END IF

    IF paid = FALSE THEN
        INPUT try_again_choice (Yes or No)
        IF try_again_choice = "No" THEN
            SET try_again = FALSE
            DISPLAY "Payment Not Completed"
        END IF
    END IF
END WHILE
END
```
