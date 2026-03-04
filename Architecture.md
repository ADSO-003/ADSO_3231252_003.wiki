# Software Architecture Diagram 
<img width="672" height="473" alt="Captura de pantalla 2026-03-03 065043" src="https://github.com/user-attachments/assets/84ec96ce-49bf-4ca5-b0bb-7433341169c2" />

# Component Diagram
<img width="1148" height="613" alt="Captura de pantalla 2026-03-03 182434" src="https://github.com/user-attachments/assets/d3b5140e-9fc7-444e-bae5-8a4b998d10cb" />

# Deployment Diagram
<img width="880" height="665" alt="Diagrama de Despliegue" src="https://github.com/user-attachments/assets/939ad8e9-9fa3-4fd6-963f-f9aadb160a7d" />

# Class Diagram
<img width="771" height="664" alt="image" src="https://github.com/user-attachments/assets/9aa89d76-43e7-416f-b312-e449885d0a11" />

# Entity Relationship Diagram (MER)
<img width="1422" height="1004" alt="MER_y drawio" src="https://github.com/user-attachments/assets/73e599ef-1407-4bfe-a7fe-3b1ff4c7b72e" />


# Context Diagram (C4 - Level 1)
<img width="818" height="710" alt="image" src="https://github.com/user-attachments/assets/978ddc7a-1a33-4863-aa79-990d062992a2" />


# Sequence Diagram / User Log
<img width="1297" height="755" alt="image" src="https://github.com/user-attachments/assets/bfd99c9a-3de0-479b-9860-7552458a15e6" />

1. “Enter registration details (email, password)”

2. “POST /registration (email, password)”

3. “Check if email exists”

4. “Email available”

5. “Save user”

6. “User created successfully”

7. “HTTP 201 – User created”

8. “Registration successful”

# Sequence diagram / Stay payment
<img width="1253" height="701" alt="image" src="https://github.com/user-attachments/assets/8b3d1cc3-ff38-401c-9ff4-d84285901d78" />

1. Select area and time slot.

2. "POST /reserve(Area and Time Slot Details).

3. Check Availability.

4. Area Available.

5. Create Reservation (Status: Pending)

6. Confirm Reservation Created.

7. Select “Pay.”

8. POST / Payment(reservation_id).

9. Process Payment.

10. Payment Approved.

11. Update Reservation = paid.

12. Payment Confirmation.

13. Display Success Message. 




