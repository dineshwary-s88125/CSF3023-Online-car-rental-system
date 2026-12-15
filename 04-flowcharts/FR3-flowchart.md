# FR4: Payment Processing

```mermaid
flowchart TD
    A(["Start"]) --> B[/"Input booking_id"/]
    B --> C["Get rental_price and rental_days"]
    C --> D["total_price = rental_price x rental_days"]
    D --> E[/"Display total_price"/]
    E --> F["Set paid = FALSE, try_again = TRUE"]
    F --> G{"paid = FALSE AND try_again = TRUE?"}
    G -- No --> Z(["End"])
    G -- Yes --> H[/"Input payment_details"/]
    H --> I["Validate payment_details"]
    I --> J{"Details valid?"}
    J -- Yes --> K["Process payment"]
    K --> L{"Payment successful?"}
    L -- Yes --> M["Set paid = TRUE"]
    M --> N[/"Display Payment Successful"/]
    N --> O["Generate receipt"]
    O --> P[/"Display receipt"/]
    P --> G
    L -- No --> Q[/"Display Payment Failed"/]
    J -- No --> R[/"Display Invalid Payment Details"/]
    Q --> S{"paid = FALSE?"}
    R --> S
    S -- No --> G
    S -- Yes --> T[/"Input try_again_choice"/]
    T --> U{"try_again_choice = No?"}
    U -- Yes --> V["Set try_again = FALSE"]
    V --> W[/"Display Payment Not Completed"/]
    W --> G
    U -- No --> G
```
