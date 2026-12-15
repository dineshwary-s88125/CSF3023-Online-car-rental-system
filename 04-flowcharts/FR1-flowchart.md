# FR1: User Registration and Login

```mermaid
flowchart TD
    A(["Start"]) --> B[/"Display 1. Register, 2. Login"/]
    B --> C[/"Input choice"/]
    C --> D{"choice = 1?"}
    D -- Yes --> E[/"Input name, email, password"/]
    E --> F{"Email already exists?"}
    F -- Yes --> G[/"Display Email already registered"/]
    F -- No --> H["Save name, email and password"]
    H --> I[/"Display Registration Successful"/]
    D -- No --> J{"choice = 2?"}
    J -- Yes --> K[/"Input email, password"/]
    K --> L{"Email exists AND password correct?"}
    L -- Yes --> M[/"Display Login Successful"/]
    L -- No --> N[/"Display Invalid email or password"/]
    J -- No --> O[/"Display Invalid choice"/]
    G --> Z(["End"])
    I --> Z
    M --> Z
    N --> Z
    O --> Z
```
