# Functional Requirements

## FR1: User Registration and Login
The system shall allow a customer to create an account with name, email and password, and log in. The system validates the details. It rejects a duplicate email during registration, and it rejects a wrong password during login.

## FR2: Search and Select Car
The system shall allow a customer to search cars by date, car type and price, and view only the cars that are available. The customer selects one car from the results to continue to booking.

## FR3: Make and Cancel a Booking
The system shall allow a logged-in customer to select rental dates, check availability, and confirm the booking. The system rejects the booking if the car is already taken for those dates. The customer may cancel a booking before the pickup date, and the car becomes available again.

## FR4: Payment Processing
The system shall calculate the total rental price, validate the payment details, process the payment, and issue a receipt. If the payment fails, the system shows an error and allows the customer to try again.

## FR5: Admin Manage Cars and Approve Bookings
The system shall allow the admin to log in, add, edit or remove cars, and approve or reject pending bookings. When a booking is approved, the car status changes to "Rented". When a booking is rejected, the customer is notified.
