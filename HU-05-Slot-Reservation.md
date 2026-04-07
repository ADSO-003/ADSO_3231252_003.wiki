# HU-05 – Slot Reservation

| Field | Detail |
|-------|--------|
| *Identifier* | HU-05 |
| *Name* | Slot Reservation |
| *Description* | As a citizen, I want to request a reservation for a slot in a specific zone, so that I can secure my parking space for a determined period of time. |
| *Acceptance Criteria* | 1. The user must select an available zone and choose one of their previously registered vehicles. <br>2. The backend must verify zone availability, ensuring cupos_disponibles >= 0. <br>3. If the zone has no available slots, the system must disable the reserve button and show an alert. <br>4. Upon confirmation, the system must create the reservation record with its UUID, associate it to the zone and user, and prepare it for the simulated payment flow. <br>5. Available slots must decrease by 1 after a successful reservation. |
| *Mockups* | |
| *Author* | @MichaellIsaza |

---

*Review*

| Criteria | Comment | Reviewed by |
|----------|---------|-------------|
| Complete | | |
| Consistent | | |
| Negotiable | | |
| Valuable | | |
| Estimable | | |
| Small | | |
| Testable | | |