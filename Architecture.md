# Software Architecture Diagram 
<img width="816" height="775" alt="image" src="https://github.com/user-attachments/assets/04f3c66f-7e61-48ec-8017-2ae34f65e677" />

# Component Diagram
part1:
<img width="1671" height="537" alt="Captura de pantalla 2026-04-07 070733" src="https://github.com/user-attachments/assets/f57b17f1-0d08-4e2b-a3db-26772021e83b" />

part2:
<img width="1810" height="429" alt="image" src="https://github.com/user-attachments/assets/ccc19bfa-5e75-44ec-b42c-e3b1d17df35d" />
 
# Deployment Diagram
<img width="671" height="734" alt="Diagrama Despliegue" src="https://github.com/user-attachments/assets/1a5296b1-7e5c-4b51-a365-0eb7378d332c" />

# Class Diagram
<img width="575" height="574" alt="image" src="https://github.com/user-attachments/assets/a6164829-93af-49e1-a698-36a980d463b3" />


# Entity Relationship Diagram (MER)
<img width="1422" height="1004" alt="MER_y drawio" src="https://github.com/user-attachments/assets/73e599ef-1407-4bfe-a7fe-3b1ff4c7b72e" />


# Context Diagram (C4 - Level 1)
<img width="818" height="710" alt="image" src="https://github.com/user-attachments/assets/978ddc7a-1a33-4863-aa79-990d062992a2" />


# Sequence Diagram / User Log
![WhatsApp Image 2026-03-23 at 10 53 32 AM](https://github.com/user-attachments/assets/670c6ec0-643a-40bf-81f8-ada27fadfc39)

1. User Registration Flow
2. User enters email + password + confirm password
3. Front end validates password format
4. Front end compares password and confirm password
5. Front end shows error if invalid format or passwords do not match
6. Front end sends POST /registration (email, password) to Backend
7. Backend verifies if the email exists in Database
8. Database responds: Mail available
9. Backend saves user in Database
10. Database confirms: User created successfully
11. Backend responds: HTTP 201 – User created
12. Front end shows: Successful registration
Alternative flow (error)
13. Database responds: Email already registered
14. Backend responds: HTTP 400 – Email already exists
15. Front end shows: The email is already registered


# Sequence diagram / Stay payment
![WhatsApp Image 2026-03-23 at 11 38 00 AM](https://github.com/user-attachments/assets/919042e4-1347-44dc-80cb-15db9353dbfd)

Reservation and Payment Flow
1. User selects area and schedule
2. Front end sends POST /reserve (location and schedule details) to Backend
3. Backend checks availability in Database
4. Database responds: Available area
5. Backend creates reservation (status: Pending)
6. Backend responds: HTTP 201 – Reservation created
7. Front end shows reservation confirmation
8. User selects "Pay"
9. Front end sends POST /payment (reservation_id) to Backend
10. Backend sends request to Payment Gateway
11. Payment Gateway processes payment
12. Payment Gateway responds: Payment approved
13. Backend updates reservation = "Paid" in Database
14. Backend responds: HTTP 200 – Payment successful
15. Front end shows payment confirmation
16. User sees success message
Alternative flows
Area not available:
17. Database responds: Area not available
18. Backend responds: HTTP 400 – Area not available
19. Front end shows error message
Payment failed:
20. Payment Gateway responds: Payment failed
21. Backend responds: HTTP 400 – Payment failed
22. Front end shows error message


