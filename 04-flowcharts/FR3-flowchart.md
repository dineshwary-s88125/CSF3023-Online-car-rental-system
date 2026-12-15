# FR5: Admin Manage Cars and Approve Bookings

```mermaid
flowchart TD
    A(["Start"]) --> B[/"Input admin_username, admin_password"/]
    B --> C{"Admin login successful?"}
    C -- No --> D[/"Display Admin Login Failed"/]
    C -- Yes --> E[/"Display 1. Add Car, 2. Edit Car, 3. Remove Car, 4. Approve Booking"/]
    E --> F[/"Input choice"/]
    F --> G{"choice = 1?"}
    G -- Yes --> H[/"Input car_details"/]
    H --> I["Add car to system"]
    I --> J[/"Display Car Added Successfully"/]
    G -- No --> K{"choice = 2?"}
    K -- Yes --> L[/"Input car_id, updated_details"/]
    L --> M["Update car details"]
    M --> N[/"Display Car Updated Successfully"/]
    K -- No --> O{"choice = 3?"}
    O -- Yes --> P[/"Input car_id"/]
    P --> Q["Remove car from system"]
    Q --> R[/"Display Car Removed Successfully"/]
    O -- No --> S{"choice = 4?"}
    S -- Yes --> T[/"Input booking_id"/]
    T --> U["Check booking details"]
    U --> V{"Booking is pending?"}
    V -- No --> W[/"Display Booking Not Found or Not Pending"/]
    V -- Yes --> X[/"Display 1. Approve, 2. Reject"/]
    X --> Y[/"Input decision"/]
    Y --> AA{"decision = 1?"}
    AA -- Yes --> AB["Approve booking, set car status to Rented"]
    AB --> AC[/"Display Booking Approved"/]
    AA -- No --> AD{"decision = 2?"}
    AD -- Yes --> AE["Reject booking, notify customer"]
    AE --> AF[/"Display Booking Rejected"/]
    AD -- No --> AG[/"Display Invalid Decision"/]
    S -- No --> AH[/"Display Invalid Choice"/]
    D --> Z(["End"])
    J --> Z
    N --> Z
    R --> Z
    W --> Z
    AC --> Z
    AF --> Z
    AG --> Z
    AH --> Z
```
