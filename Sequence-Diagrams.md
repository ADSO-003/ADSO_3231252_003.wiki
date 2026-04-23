## User Log

<img width="1300" height="796" alt="WhatsApp Image 2026-03-23 at 10 53 34 AM" src="https://github.com/user-attachments/assets/2c6509a0-2cf5-49fc-905f-dcfacf6c94c5" />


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

## Stay payment <br>

<img width="1058" height="768" alt="image" src="https://github.com/user-attachments/assets/55991a0a-4694-4d53-98dc-61ed1358c218" />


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

