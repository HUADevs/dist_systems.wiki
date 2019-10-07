# Internal Car Insurance Management System - Design Issue
### George Alexandridis - 21404

### Marios Alexiou - 21405

### Evan Markou - 21461

##### \* All authors contributed equally.
#

**Contents**

- [Reference and description of services (UML Use Case)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#reference-and-description-of-services-uml-use-case)
- [Structure Description](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#structure-description)
	- [Internal insurance management system relationships (ER Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#internal-insurance-management-system-relationships-er-diagram)
	- [User Directory Management System Classes (UML Class Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#user-directory-management-system-classes-uml-class-diagram)
- [Service Functionality Description (Internal Insurance System)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#service-functionality-description-internal-insurance-system)
	- [Registration of new insurance (UML Activity Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#registration-of-new-insurance-uml-activity-diagram)
	- [Damage declaration and approval (UML Sequence Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#damage-declaration-and-approval-uml-sequence-diagram)
- [Service Functionality Description (User Management System)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#service-functionality-description-user-management-system)
	- [Create a New User (UML Activity Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#create-a-new-user-uml-activity-diagram)
	- [Modify / Delete User Information (UML Activity Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#modify--delete-user-information-uml-activity-diagram)
	- [Role Registration (UML Activity Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#role-registration-uml-activity-diagram)
	- [Delete Role (UML Activity Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#delete-role-uml-activity-diagram)
	- [Registering / Updating / Deleting Supported Services (UML Sequence Diagram)](https://github.com/HUADevs/dist_systems/wiki/Design-Issue#registering--updating--deleting-supported-services-uml-sequence-diagram) 


## Reference and description of services (UML Use Case)

![Use case diagram](https://drive.google.com/uc?id=1ds62aSOjaJ9IaX4YT0wDez8Tu6PA8fZ9)

*Figure 1 - Use Case Diagram*

The internal insurance management system includes services such as new insurance filing, insurance details viewing, damage reporting and approval. All of these services are performed by the employee except for the approval of damages of more than EUR 300 which incurred by the sales manager and the executive manager (they can normally perform all the actions of the ordinary employee as well). The prerequisite for performing the services is of course to log in with the appropriate username and password.
There is also a user directory service management system that is separate and accessible only by the system administrator. It can create, modify, and delete system users, roles, and supported services.

## Structure Description

### Internal insurance management system relationships (ER Diagram)

![ER diagram](https://drive.google.com/uc?id=1cvROvW756yx0dBCcdH8XgDM2AKHwq-P5)

*Figure 2 - ER Diagram - Insurance Management System Database Tables*

Key relationships for the internal insurance management system include customer, vehicle, insurance, damage form and event history.
The customer may have more than one vehicle (1-to-many relationship), while one vehicle may have only one insurance (1-to-1).
Therefore a customer may have more than one insurance, one for each vehicle.
In the damage form relationship, the loss forms are stored for later approval by the person responsible.
The event history includes details of the client's history (if any).

### User Directory Management System Classes (UML Class Diagram)

![Class Diagram](https://drive.google.com/uc?id=1gxJ9nFIfd5t9LzRYwPmJaobvdFjrgQbN)

*Figure 3 - Class Diagram*

We follow the logic of the MVC Pattern. In the diagram above we can see the two main packages of the application (Data, Controller). Data will be what its objects are stored in the database. That is, each class is a table and the attributes are the numbers.
All attributes have getters / setters because they are, as objects, all private.
The package controller has the classes for each table and all the methods corresponding to the actions of the administrator.
All Views logic is covered by JSP & static files.

## Service Functionality Description (Internal Insurance System)

### Registration of new insurance (UML Activity Diagram)

![Register new insurance activity diagram](https://drive.google.com/uc?id=1PhUDDpS6d_13rT5gY9H0vg9dnzPsSfXj)

*Figure 4 - Activity Diagram - New Insurance Registration Procedure*

After entering the service, the employee enters the name of the client he wants to insure.
If the customer does not already exist (no other insurance in the company) in the internal database then his data is searched in a national database.
The employee then completes an application for new insurance.
If there is a problem with the request, the employee is informed to correct it.
If all goes well, the system calculates the price and the discount, if any, and shows them to the employee.
Afterwards if the employee approves the insurance then it is stored in the database together with the customer and vehicle details (if not available).

### Damage declaration and approval (UML Sequence Diagram)

![Damage Declaration Sequence Diagram](https://drive.google.com/uc?id=1h5XaNu7QwdoTuyrwAP9JgRtZhEZ5ID3v)

*Figure 5 - Sequence Diagram - Damage Declaration and Approval*

The employee sends a request at the push of a button to the system, and the system sends back a damage report form.
The employee shall complete the form, even if the total amount of insurance calculated exceeds EUR 300 and is less than EUR 2000.
Thus the form is stored on the database but no cover amount is made until it is accepted by the sales manager.
The system alerts the sales manager that a damage statement is pending for confirmation.
At a subsequent time, the manager searches for the form from the base and the system returns it.
He then checks the form and, if he considers it acceptable or not, the employee can be informed about it from the list of all damages.

## Service Functionality Description (User Management System)

### Create a New User (UML Activity Diagram)

![New User Activity Diagram](https://drive.google.com/uc?id=1qXsBH4mUj9kgMdbgFryiA4UpmY8fvk4b)

*Figure 6 - Activity Diagram - New User Creation*

The administrator logs in using admin credentials and chooses to add a new user to the system. Then the system sends him a form and he fills it out.
The system validates the form and, if it is correct, it adds the new user in the database. It also sends a success message to the admin. If there is an error, the system notifies the administrator to correct it.

### Modify / Delete User Information (UML Activity Diagram)

![Modify user info Activity Diagram](https://drive.google.com/uc?id=1XL8fU-jXhQfTJUrKZFEbbMLPNuek0aWA)

*Figure 7 - Activity Diagram - Modify User Information*

<u>**Modify User Information:**</u> 
- Initially, the admin is logged into the system.
- Selects the user list.
- Selects an existing user.
- Selects user editing.
- Edits the form with existing user data.
- If valid, the altered user information is saved to the base.


![Delete user information Activity Diagram](https://drive.google.com/uc?id=1p9uuQwvmo6RC_hLz_W5wLURTUZ-lPTkO)

*Figure 8 - Activity Diagram - Delete User Information*

<u>**Delete User Information:**</u>
- Initially, the admin is logged into the system.
- Selects the user list.
- Selects an existing user.
- Selects user deletion.
- A message appears to confirm the deletion. If the admin clicks yes the user is deleted from the base, otherwise it simply returns to the previous menu.


### Role Registration (UML Activity Diagram)

![Role Registration Activity Diagram](https://drive.google.com/uc?id=1ZbXQTN9BYMUF4J4irHk4EdeiPG0jI6fY)

*Figure 9 - Activity Diagram - New Role Registration*

<u>**New Role Registration:**</u>
- Initially, the admin is logged into the system.
- Selects role management.
- Selects new role registration.
- A form for filling in the new role details is displayed. The form is checked for errors. If available, the system updates with a message. If the form is correct the role is stored in the base.

### Delete Role (UML Activity Diagram)

![Delete Role Activity Diagram](https://drive.google.com/uc?id=1y6X1mrHww1QoAPUpfxJtYrAheyRUJSV2)

*Figure 10 - Activity Diagram - Delete Role*

<u>**Delete Existing Role:**</u>
- Initially, the admin is logged into the system.
- Selects role management.
- Selects an existing role for deletion.
- A message appears to confirm the deletion of the role. If yes, the role is deleted from the base. Otherwise it returns to the previous menu.

### Registering / Updating / Deleting Supported Services (UML Sequence Diagram)

![Reg/Upd/Del supported services sequence diagram](https://drive.google.com/uc?id=1sM-KoG33PE38p1clWAXGULjZ4WwwIjrw)

*Figure 11 - Sequence Diagram - Registration / Update / Deletion of Supported Services*

<u>**Registration / Update / Deletion of Supported Services:**</u>
- Initially, the admin is logged into the system.
- A list of management options (role management, user management, service management) is displayed on the home screen.
- The admin chooses service management.
- A list of available services is displayed as well as an option to register a new service.
- If the admin chooses to register a new service, a form will appear to fill in the details of the new service. The form is checked for errors and if found, the system updates with a message. If the form is correct the service is stored in the base.
- If the admin selects the list of services, options for deleting and editing the service are displayed.
- If the admin chooses to delete the service, a message confirms the deletion. If the user clicks yes the service is deleted from the database and the system returns to the list of services.
- If the admin chooses to edit the service, an edit form appears again. Once completed, the updated service is stored.

**End of Report**
