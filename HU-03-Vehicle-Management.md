# HU-03 – Vehicle Management

| Field | Detail |
|-------|--------|
| **Identifier** | HU-03 |
| **Name** | Vehicle Management |
| **Description** | As a citizen, I want to register, view and manage my vehicles in the system, so that I can associate them to my future parking reservations. |
| **Acceptance Criteria** | 1. The registration form must request the vehicle data and associate it to the user's UUID via foreign key. <br>2. The license plate field is mandatory (NOT NULL) and must be validated as unique (UNIQUE) across the entire database. <br>3. A single user may register multiple vehicles, following the 1:N cardinality defined in the data model. <br>4. If the user attempts to register a license plate that already exists, the system must return a clear HTTP error indicating the duplicate. <br>5. The user must be able to edit and delete their registered vehicles. <br>6. A vehicle cannot be deleted if it has an active reservation. |
| **Mockups** |  |
| **Author** | @MichaellIsaza |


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