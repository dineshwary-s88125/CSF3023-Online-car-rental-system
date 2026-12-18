# FR1: User Registration and Login

```
START
DISPLAY "1. Register"
DISPLAY "2. Login"
INPUT choice

IF choice = 1 THEN
    INPUT name
    INPUT email
    INPUT password
    IF email already exists THEN
        DISPLAY "Email already registered"
    ELSE
        SAVE name, email and password
        DISPLAY "Registration Successful"
    END IF
ELSE IF choice = 2 THEN
    INPUT email
    INPUT password
    IF email exists AND password is correct THEN
        DISPLAY "Login Successful"
    ELSE
        DISPLAY "Invalid email or password"
    END IF
ELSE
    DISPLAY "Invalid choice"
END IF
END
```
