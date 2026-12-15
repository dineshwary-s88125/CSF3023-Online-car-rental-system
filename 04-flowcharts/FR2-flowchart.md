# FR2: Search and Select Car

```mermaid
flowchart TD
    A(["Start"]) --> B[/"Input pickup_date, return_date, car_type, price_range"/]
    B --> C["Search cars by dates, type and price"]
    C --> D{"Available cars found?"}
    D -- No --> E[/"Display No Available Cars Found"/]
    D -- Yes --> F[/"Display available cars"/]
    F --> G[/"Input selected_car"/]
    G --> H{"selected_car exists in results?"}
    H -- Yes --> I[/"Display Car Selected Successfully, Proceed to Booking"/]
    H -- No --> J[/"Display Invalid Car Selection"/]
    E --> Z(["End"])
    I --> Z
    J --> Z
```
