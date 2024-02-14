
![Admin](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-2/assets/148021278/8d921e2c-7c86-464a-b213-d650ef9d5d08)
# User Personas

**Registered users**:  
Registered users gain Enhanced Apartment Details, the ability to save favorite listings, and access to additional features like commute options. In future iterations, the platform is planned to support information on the proximity of public transportation such as metro or bus stops in the property details.

Furthermore, users will be able to provide owner/broker details(email or phone) for each property, helping them connect with the relevant contact person. A filter is planned to be added  to enable users to sort listings based on broker fee options.

Listing will include support for images/photos of properties, with a layout of the property displayed in the images to provide a comprehensive view. Users will be able to see the availability dates for each property, allowing for more informed decision-making during their search.

**Landlords**:  
Landlords will be able to submit a verification form for listing, and verified owners(needs to provide ownership certificate) will manage their listings, updating information, uploading images of the property, and specifying availability dates.

**Admins**:  
Admins will continue to oversee user accounts, flag inappropriate content, verify submissions, and ensure data accuracy. The addition of these planned features in future iterations will further enhance the overall user experience and functionality of RentWiseNYC beyond the current MVP.

# Epics
### EPIC: Account SignUp/Login 
User:
- As a user, I want to be able to create an account by providing an nyu email and password.
- As a user, I want to be able to log into my account using my nyu email and password.
- As a user, I want to be able to reset my account via email if I forget my password.

Landlord:
- As a landlord, I want to sign up for a landlord account using email,password and document of ownership(verified manually by admin)
- As a landlord, once verified I want to log into my account using the email and password.
- As a landlord, I want to reset my account via email if I forget the password..

Admin
- As an admin, I want to login using admin credentials and reset the password of my account via email.


### EPIC: Profile Management 
- As a user, I want to be able to create, edit, and update my account profile.
- As a landlord, I want to be able to create, edit, and update my account profile


### EPIC: User Management - Administrator
- As an administrator, I should be able to deactivate user accounts if the user breaks the terms of service
- As an administrator, I should be updated with comments, posts, or images that users or landlords have reported
- As an administrator, I should be able to delete or approve user-reported comments, posts, or images 

### EPIC: Moderate listings - Administrator 
- As an administrator, I want to be able to remove listings that violate the platform's terms of service to maintain a trustworthy environment.

### EPIC: User and Landlord authentication- Administrator
- As an administrator, I want to be able to automatically verify a user’s NYU email address using string or pattern matching.
- As an administrator, I want to review and verify documents submitted by landlords to confirm their ownership and authenticity.
- As an administrator, I want to approve verified landlords so they can start listing their properties on the platform.
- As an administrator, I want to have a mechanism to flag and follow up on landlords with questionable documentation for further verification.


### EPIC: Search and Browse listings - user
- As a user, I want to search for listings based on location, price, and amenities to find apartments that match my needs.
- As a user, I want to browse listings on a map to visually identify available apartments in my desired areas.
- As a user, I want to browse listings as a list.
- As a user, I want to be able to filter the listings based on some criteria


### EPIC: Manage his favorites list - user
- As a user, I want to view my favorites list.
- As a user, I want to add or remove listings from my favorites list to easily access apartments I'm interested in.


### EPIC: Post and manage his listings - landlord
- As a landlord, I want to post new listings with detailed descriptions, photos, price, amenities and availability dates to attract potential renters.
- As a landlord, I want to edit and update my listings to ensure all information is current and accurate.
- As a landlord, I want to post my contact information in the listing.

### Admin Activity Diagram:
![Admin Activity Diagram](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-2/assets/148021278/0ceceb51-11f3-42e6-958c-4d3293efdfcf)


### Landlord Activity Diagram:
![Landlord activity diagram](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-2/assets/148021278/484103e4-fd03-41d9-a39e-f0e08c745d3a)


### User Activity Diagram:
![User Activity diagram](https://github.com/gcivil-nyu-org/INET-Wednesday-Spring2024-Team-2/assets/148021278/c8e345fb-f6da-4f4a-9726-142128756f54)
