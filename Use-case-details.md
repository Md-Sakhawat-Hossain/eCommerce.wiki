# Use case details

# 1. Title: Register

Actor: User

**Scenario**

1. User has to put information like email, name, phone number as asked 
to create the account.

2. User will be send a verification code.

3. After proper verification, User will be asked to put a password and 
name/email for the account.

4. User will be asked for a reliable phone number/email to retrieve the 
account in case the user doesn’t remember the password.

5. A registered account for the user will be created.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that support internet service.

3. Users have access to the internet.

4. Users are familiar with web browsing and can interact with websites.

**Post Condition**
 
1. Successful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 2. TITLE: LOGIN

**Actor: USER**

**SCENARIO**

1. User has to put their password and email/name to sign in.

2. User password will be verified to successfully log in.

3. User will be send a message or an email to retrieve the account in 
case the user forgets the password.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. Users have a registered account.

**Post Condition** 

1. Successful: User have a registered account.

2. Unsuccessful: Account registration failed.
 
3. Exception: Stay in the same page.

**3. Title: Service view**

**Actor: User**

**Scenario**

1. User can view through the services listed.

2. User can select the option to view services sorted by their kind.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. User has a registered account.

**Post Condition** 

1. Successful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 5. Title: Add Service
 
**Actor: User**

**Scenario**

1. Users can select their desired services.

2. Users selected services will be added in to the cart.

3. Users can delete a service from the cart if they want.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. User has a registered account.

**Post Condition**

1. Successful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 6. Title: Complete checkout

**Actor: User**

**Scenario**

1. Users can proceed for checkout after adding their selected services to the cart.

2. Users can pay using credit card service/bkash.

3. User can choose cash on delivery.

4. User will be send a confirmation email/message.
 
5. Users will be updated about their order and delivery status.

6. User can choose to cancel order within a fixed duration.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. User has a registered account.

**Post Condition**

1. Succesful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 7. Title: Logout

**Actor: User**

**Scenario**

1. User can choose the “Log out” option to sign out from their devices.

2. User can choose the “save password” option for the password to 
be saved in their device. That would not require them to input 
password again the next time they try to sign in.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. User has a registered account.

**Post Condition**

1. Successful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 8. TITLE: Review

**Actor: User**

**Scenario**

1. User has an option to write review about the business and the services.

2. User can rate the service.

**Exception**

1. Too many server request at a time. Not controllable for the server.

2. Too many user at a time causing server traffic.

3. User input error.

**Precondition**

1. Users can read and write in English.

2. Users have devices that supports internet service.

3. Users have access to the internet.

4. Users are familiar to web browsing and can interact with websites.

5. User has registered account.

6. User has used the services.

**Post Condition**
 
1. Succesful: User have a registered account.

2. Unsuccessful: Account registration failed.

3. Exception: Stay in the same page.

# 9. TITLE: Admin Board

**Actor: Admin**

**Scenario**

1. Admin can cancel order at any time.

2. Admin looks after payment status of every user.

3. Admin verifies the payment and checkout of the users.
 
4. Admin can add/delete services.

**Post Condition** 

1. Successful: Admin successfully evaluates the website.
 
2. Unsuccessful: Error.

**Exception**

1. Stay in the same page.
