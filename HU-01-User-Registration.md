# HU-01 – User Registration

| Field | Detail |
|-------|--------|
| *Identifier* | HU-01 |
| *Name* | User Registration |
| *Description* | As a user, I want to register on the SIGMUI platform by entering my personal data and my vehicle data, in order to be able to use the parking area reservation service. |
| *Acceptance Crit eria* | Suceessful registration <br> 1.The form must request the following information:<br><br>•	Full name<br><br>•	email <br><br>•	 password<br><br>•	Confirm Password <br><br>•	Type of document<br><br>•	document number<br><br>•	 phone<br><br>•	 Vehicle license plate<br><br>•	make and model.<br><br>2.	1. When the user correctly completes all the data and submits the form, the system must:<br><br>• Verify that the email address and license plate number are not already registered.<br><br>• Save the encrypted password (using bcrypt).<br<br>• Create the user and register their vehicle in the database.<br><br>• Display a message saying: “Registration complete. Please log in.”<br><br>• Send the user to the login screen (HU002).<br><br>Form Validations (Frontend and Backend)<br><br>• All required fields must be completed.<br><br>• The email address must be in a valid format (example@email.com) and cannot be repeated.<br><br>

|
| *Mockups* |  |
| *Author* | Stiven Sanchez |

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