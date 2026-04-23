User Log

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

