# Internal user manual for car insurance management (Intranet)


### George Alexandridis - 21404

### Marios Alexiou - 21405

### Evan Markou - 21461

##### \* All authors contributed equally.
#

**Contents**

- [Employee Guidelines](https://github.com/HUADevs/dist_systems/wiki/Home/#Employee-Guidelines)
	- [System Login](https://github.com/HUADevs/dist_systems/wiki/Home/#System-Login)
	- [Homepage](https://github.com/HUADevs/dist_systems/wiki/Home/#Homepage)
	- [Insurances](https://github.com/HUADevs/dist_systems/wiki/Home/#Insurances)
		- [Create New Insurance](https://github.com/HUADevs/dist_systems/wiki/Home/#Create-New-Insurance)
		- [View Insurance List](https://github.com/HUADevs/dist_systems/wiki/Home/#View-Insurance-List)
	- [Damages](https://github.com/HUADevs/dist_systems/wiki/Home/#Damages)
		- [Declare Damage](https://github.com/HUADevs/dist_systems/wiki/Home/#Declare-Damage)
		- [View all Damages](https://github.com/HUADevs/dist_systems/wiki/Home/#View-all-Damages)
		- [View all Damages for Approval](https://github.com/HUADevs/dist_systems/wiki/Home/#View-all-Damages-for-Approval)
		- [Damage Overview](https://github.com/HUADevs/dist_systems/wiki/Home/#Damage-Overview)
- [Administrator Instructions](https://github.com/HUADevs/dist_systems/wiki/Home/#Administrator-Instructions)
	- [System Login](https://github.com/HUADevs/dist_systems/wiki/Home/#System-Login-1)
	- [Homepage](https://github.com/HUADevs/dist_systems/wiki/Home/#Homepage-1)
	- [Users](https://github.com/HUADevs/dist_systems/wiki/Home/#Users)
		- [Add New User](https://github.com/HUADevs/dist_systems/wiki/Home/#Add-New-User)
		- [Editing / Deleting Users](https://github.com/HUADevs/dist_systems/wiki/Home/#Editing-/-Deleting-Users)
	- [Roles](https://github.com/HUADevs/dist_systems/wiki/Home/#Roles)
		- [Add New Role](https://github.com/HUADevs/dist_systems/wiki/Home/#Add-New-Role)
		- [Editing / Deleting Roles](https://github.com/HUADevs/dist_systems/wiki/Home/#Editing-/-Deleting-Roles)
	- [Services](https://github.com/HUADevs/dist_systems/wiki/Home/#Services)       
		- [Add New Services](https://github.com/HUADevs/dist_systems/wiki/Home/#Add-New-Service)
		-  [Editing / Deleting Services](https://github.com/HUADevs/dist_systems/wiki/Home/#Editing-/-Deleting-Services) 



## Employee Guidelines

### System Login

When logged in, the following fields will appear where the employee must enter his username **(1)** (or his email) and his password **(2)**. Using valid data the employee is redirected to the system homepage.

![Employee system login](https://drive.google.com/uc?id=1NhPOuwu3hkzGfDcbnZ14c9KXahYyconX)
 
*Figure 1 - Login Page*



  ### Homepage
  
 From the homepage, employees have access to all the functions of the internal system. They can request a new insurance service or report an accident by clicking the `Add` button **(2)**. The system can display all insurances or damages by clicking the `View` button **(3)**. For the Sales Manager and Executive, it is also possible to view pending damage forms by tapping on `Check` **(5)**. All functions are also available from the available navigation bar **(1)** where there is also a disconnect button **(4)** to exit the system.
 
![Employee Homepage](https://drive.google.com/uc?id=17FFyNdbyIlXo8SKWtdI0jNfNYw2xL78A)

*Figure 2 - Employee Homepage*


### Insurances 

 #### Create  New Insurance

To submit new insurance, the employee first searches for the vehicle to be insured using its registration plate number **(1)**.
 
![Find Vehicle](https://drive.google.com/uc?id=1__fuk-icp0xufEIH9jm9OuRROMT6lKuq)

*Figure 3 - Vehicle Search*

The following page contains information about the vehicle **(2)** and the owner-customer **(1)**, as well as options **(3)** for further details on the insurance to be made. (insurance type, duration in years, driver under 23 option). The employee, pressing the `Add` button **(4)**, is led to the insurance review.

![Create New Insurance](https://drive.google.com/uc?id=1UkW9NHqOpRdZuXZAuq3NEv2Fb0GOjEOS)

*Figure 4 - Insert Insurance Details*

The review again shows some customer and insurance information as well as the cost of this particular insurance and the corresponding discount **(1)** (if any). The employee can cancel the creation of new insurance by pressing the `Cancel` button **(2)**, edit it by clicking the `Edit` button **(3)** or validate the security by clicking the `Save` button **(4)**.

![Review Insurance](https://drive.google.com/uc?id=1y67vBStWIZ3ptAG7BzMDcn80ji6pIWl1)

*Figure 5 - Insurance Overview*

#### View Insurance List

 In the list, next to each insurance and its details, there are the `Delete` **(2)** and `DeclareDamage` **(3)** buttons to delete insurances and declare damages respectively. In the first case, the selected insurance is removed directly from the system, while in `DeclareDamage` the employee is redirected to the damage statement page for that insurance. There is also a search bar above the list **(1)**. From there, the employee can easily find the appropriate insurance by typing in the vehicle registration plate.
 
![View insurance list](https://drive.google.com/uc?id=1qHz6GV4395Rp-2wroPBasv5UNGbS9OKI)

*Figure 6 - List of Insurances*

### Damages

#### Declare Damage

On the damage form submission page, the employee must enter the damage description in the `Description` **(1)** field (limit up to 100 characters). In addition, the corresponding cost **(2)** of the damage must be placed (in decimal) according to the customer 's documents as well as a photograph of **(3)** the damage (supported image types are: jpg, jpeg and png). Clicking `Submit` **(4)** after correctly completing all fields will send the damage claim form for approval.

![Declare Damage](https://drive.google.com/uc?id=1H6BwrgFWfFtClIqzv4Pwlug4epciP5FS)

*Figure 7 - Damage submission*

#### View all Damages

This list contains all the damages for the current insured vehicles and their main data (cost, date, whether approved or not). If some damage has not yet been reviewed for approval or rejection and the employee has the authority to do so, they can click `Review` **(1)** to move to the review page. There is also a search bar **(2)** where after placing the license plate, it shows only damage to a particular vehicle.

![View all damages](https://drive.google.com/uc?id=1wfeW5F7DefhLMoD6aawmrxoA9tQ_hDfQ)

*Figure 8 - List of All Damage Forms*
 
#### View all Damages for Approval
For the executive and sales manager, there is an additional list of damage forms pending their approval. Their number can also be seen on the navigation bar **(1)**.

![View all damages for approval](https://drive.google.com/uc?id=111Ffxk9ZLZx0oKC3Z6Wl-hkkg6QWAv_Y)

*Figure 9 - Damage List for Approval (Executive/Sales Manager)*

#### Damage Overview


When the damage coverage is to be denied **(4)** or to be approved **(5)**, the damage review is displayed. This includes insurance information, **(1)** the damage photo **(2)** and the total cost **(3)**.

![Damage overview](https://drive.google.com/uc?id=1BJICYg0NXi9xbOm2apbUPbQnTnYZMimZ)

*Figure 10 - Damage Overview*


## Administrator Instructions

### System Login

Upon logging in, the following fields will appear where the system administrator must enter his username **(1)** (or his email) and his password **(2)**. Using valid credentials, the administrator navigates to the dashboard homepage.

![Admin Login Page](https://drive.google.com/uc?id=1Akh-ojqgpR2IS9VEuycAKX-nLriFnmYN)

*Figure11 - Login Page (Admin)*


### Homepage

From the homepage, the administrator has access to all the control panel functions. He/she can switch to creating a new user, a new role or a new service by pressing `Add` **(3)**. He/she can edit users, roles, or supported services accordingly by pressing the `Edit` button **(4)**. Access to all the above functions is also available from the navigation bar **(2)**, which also has the **(1)** button to exit the system.

![Admin homepage](https://drive.google.com/uc?id=1kgZB-kSYgOq5hesurkhJubCzQk7ke2iC)

*Figure 12 - Administrator Homepage*


### Users

#### Add New User

In the `Add New User` menu, the administrator can manually create a new system user. Enter it by filling in all the required fields **(1)** (name, surname, email, telephone, role, working department, username and password) and press the `Submit` button **(2)**.

![Add new user](https://drive.google.com/uc?id=1efhyJ6irCtw-2rQ6DxUkJedI3Mfvoqu7)

*Figure 13 - Addiction of New User*
 

#### Editing / Deleting Users

For editing and deleting users, a list of all users is first displayed with some of their information. Next to each user are the `Edit` **(1)** and `Delete` **(2)** buttons to edit and delete respectively. In the first case, the administrator is redirected to a page identical to that of a new user entry while clicking to delete the selected user is directly removed from the system.

![List all User](https://drive.google.com/uc?id=1cRQkx3SQKHs19dOhIUJlLWKOhMBjWPM5)

*Figure14 - List of all Users(Editing / Deleting)*


### Roles
 
#### Add New Role

In the `Add New Role` menu, the administrator can create a new role for system users. Entering it is done correctly by filling in all required fields **(1)(2)** (role name, role access to supported services) and pressing the `Submit` button **(3)**.

![Add New Role](https://drive.google.com/uc?id=1S5qfF62UzhovQ0brWCKLFjid1CnSnKPJ) 

*Figure 15 - Addition of New Role*


#### Editing / Deleting Roles

For editing and deleting roles, a list of all the roles is displayed first, indicating some of their details. Next to each role are the `Edit` **(1)** and `Delete` **(2)** buttons to edit and delete respectively. In the first case, the administrator is redirected to a page identical to that of the new role insertion while clicking to delete, the selected role is directly removed from the system.

![List of Roles](https://drive.google.com/uc?id=1NRJ-Wpu2h1grBDr_aS3xc_CemwrKovV-)

*Figure16 - List of All Roles (Editing / Deleting)*


### Services

#### Add New Service

In the `Add New Service` menu, the administrator can create a new supported service for the system. Entering it is done by filling in all required fields **(1)** (service name) and pressing the `Submit` button **(2)**.

![Add New Service](https://drive.google.com/uc?id=1xpRr0vKvthLNGCdfC7KABKeEsv50k3eH)

*Figure 17 - Addition of a New Service*


#### Editing / Deleting Services

For editing and deleting services, a list of all the services is first displayed with some of their details. Next to each service are the `Edit` **(3)** and `Delete` **(4)** buttons to edit and delete respectively. In the first case, the administrator is redirected to a page identical to that of the new service entry while clicking to delete, the service is directly removed from the system. Basic system services such as security, damage reporting, etc. cannot be processed or deleted only `Enabled` **(1)** or `Disabled` **(2)**. The `Not Available` label **(5)** indicates that the particular service has not implemented yet.

![List of Services](https://drive.google.com/uc?id=1bOZe0GYFD_yGipEIpBDrXjdbl1OR88hR)

*Figure 18 - List of All Services (Editing / Deleting)*


**End of User Manual**



