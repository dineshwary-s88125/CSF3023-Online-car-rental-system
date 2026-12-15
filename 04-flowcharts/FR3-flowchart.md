# FR3: Make and Cancel a Booking

```mermaid
flowchart TD
    A(["Start"]) --> B{"Customer logged in?"}
    B -- No --> C[/"Display Please Log In First"/]
    B -- Yes --> D[/"Display 1. Make Booking, 2. Cancel Booking"/]
    D --> E[/"Input choice"/]
    E --> F{"choice = 1?"}
    F -- Yes --> G[/"Input selected_car, pickup_date, return_date"/]
    G --> H{"return_date before or equal to pickup_date?"}
    H -- Yes --> I[/"Display Return date must be after pickup date"/]
    H -- No --> J["Check car availability"]
    J --> K{"Car is available?"}
    K -- Yes --> L["Confirm booking and save booking details"]
    L --> M[/"Display Booking Successful"/]
    K -- No --> N[/"Display Car is Already Booked"/]
    F -- No --> O{"choice = 2?"}
    O -- Yes --> P[/"Input booking_id"/]
    P --> Q["Check booking details"]
    Q --> R{"Booking exists AND not Cancelled?"}
    R -- Yes --> S{"current_date before pickup_date?"}
    S -- Yes --> T["Cancel booking and update car availability"]
    T --> U[/"Display Booking Cancelled Successfully"/]
    S -- No --> V[/"Display Cancellation Not Allowed"/]
    R -- No --> W[/"Display Booking Not Found or Already Cancelled"/]
    O -- No --> X[/"Display Invalid Choice"/]
    C --> Z(["End"])
    I --> Z
    M --> Z
    N --> Z
    U --> Z
    V --> Z
    W --> Z
    X --> Z
```
