
# FR2: Search and Select Car

```
START
INPUT pickup_date
INPUT return_date
INPUT car_type
INPUT price_range
SEARCH cars based on pickup_date, return_date, car_type and price_range

IF available cars are found THEN
    DISPLAY available cars
    INPUT selected_car
    IF selected_car exists in search results THEN
        DISPLAY "Car Selected Successfully"
        DISPLAY "Proceed to Booking"
    ELSE
        DISPLAY "Invalid Car Selection"
    END IF
ELSE
    DISPLAY "No Available Cars Found"
END IF
END
```
