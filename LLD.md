# 1.Introduction
The goal of LLD or a low-level design document (LLDD) is to give the internal logical design of the actual program code. Low-level design is created based on the high-level design. LLD describes the class diagrams with the methods and relations between classes and program specs. It describes the modules so that the programmer can directly code the program from the document.

A good low-level design document makes the program easy to develop when the proper analysis is utilized to create a low-level design document. The code can then be developed directly from the low-level design document with minimal debugging and testing. Other advantages include lower cost and easier maintenance.
# 2. Class Diagram
![Class Diagram](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/ClassDiagram(Finarr).png)

## User
The attributes associated with the user are the following:
* Username -- It is a string of characters that is unique and used to identify a user registered with the application.
* Password -- Password is maintained to ensure the safety and security of the user account. It is a string of characters set by the user , required during login.
* Email -- It is required to communicate any message related to service delivery or booking to the existing users of the application.
* Address -- It stores the address of the user, which is required while booking service.
* IsCustomer -- It is a variable that identifies the type of User -- whether the user is a customer or a service person. 
* GetDetails() -- This function refers to getting the details like Address, Email, Location etc. from the user while registering.
* ChangeDetails() -- This function is required to change details associated with a user, for example, if a user changes his location, then he needs to update his address.

## Customer
The Customer Class is derived from the User Class. The extra attributes associated with a customer in addition to the attributes of the User are the following:
* Booked Request List()-- It shows the list of all the requests booked by a customer.
* AddRequest() --This function is used to add a new request. The request is added by uploading the image of an object and then confirming the predicted request.
* CancelRequest(id) -- It is used to cancel an existing booked request. The id of the request to be cancelled is passed as a parameter in the function.
* PayRequest(id) -- It is used to pay for a completed request. The user can pay by specifying the id of the request to be paid.

## Staff
The Staff Class is derived from the User Class. The extra attributes associated with a staff member in addition to the attributes of the User are the following:
* Department -- It is the type of service offered by a service person, for example -- electrician, plumber etc.
* Rating -- Rating depends upon the feedback given by the users who booked a service for a service person. The rating acts like a recommendation system, with the help of which a user can make his choices.
* AcceptedRequestList()-- It is the list of all the requests accepted by a service person.
* AcceptRequest(id) -- This function is used to accept a particular request, booked by a customer. The request ID is a parameter to this function.
* CancelRequest(id) -- This function is used to cancel a booking request made by a customer. The request ID is a parameter to this function.
* CompletesRequest(id) -- This function is called when the serviceman completes an accepted request with ID 'id'.
* ReceiveMoney(id) -- This function is called when a customer pays for a completed request. The money is received using the id of the completed request.

### Request
The attributes and functions associated with the request class are:
* id - Uniquely identifies each request. This request number can be used for payments, cancelling, getting status, etc.
* customerUsername -- It denotes the unique username of the customer who requested the particular request of service.
* staffUsername -- It denotes the unique username of the service-staff person who is assigned to catering to the service.
* Cost -- It denotes the amount in INR currency to be paid for the service.
* isPaid -- It denotes whether payment by the end-user requesting the service has been done or not.(default='false')
* department -- It denotes the department corresponding to the service e.g. electrical, plumbing.
* Completed -- It is a boolean value denoting whether the service request is closed or still in progress.
* Rating -- Denotes the rating given to the overall user experience and service staff by the end-user after the completion of the service.
* feedback -- It is a string containing remarks and experience of the user as feedback for the system.
* getCost() -- It is a getter function to retrieve the amount to be paid for the service.
* setIsPaid() -- sets the value of the booleon value to true if paid.
* ChangeCompleted() -- sets the booleon value once the request is closed.
### Payment
This class has the following attributes and functions:
* transactionID -- It is a unique string identifying each transaction also is the primary for each payment
* fromUsername -- denotes the unique username of the person who paid the amount
* toUsername -- denotes the unique username of the person whom the payment was made.
* amount -- denotes the exact value of the payment in INR.
* time -- denotes the exact date and time when transaction was made.
* getamount() -- getter function for amount.
* getFrom() -- retrieves the username of the person who got made the payment.
* getTo()  -- retrieves the username of the person to whom the payment was made.

### Activity Diagram

 ![activity](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/acitvitydia.png)

# 3.Modules
The entire project has been divided into the following modules for easy understanding.

## 3.1.Registration for end Users and Service Staff Module
* A new End User who wants to book a service or a new service person who wants to be part of the service staff on the application will first need to register. As we will visit the web application, there will be a link to the Registration Page. A new user has to go to that page and register himself by entering the required details. These details will be stored in the database of End-User/Service Staff and will be used further to use the application. 
As the details are entered and the registration process is completed a User ID and Password is generated for logging into the system. The User ID is unique, which is necessary to manage every user easily.  We have used simple SQL Queries to insert the details entered into the databases. We also ensure that there are no duplicate users by checking that an email ID during Sign Up is not present in the database as the ID of a previous employee. 
As there are two types of Users, before registering the user will have to select one of the two profiles to register which are:
* The service staff: They will have to register by filling a form and then need to get verified after background checks and interviews. Then a username and password will be generated for them.
* The users: They will need to fill the form asking about their address, mobile no., Name and then a username and password will be generated for them.

## 3.2.Login Module
* The user enters the user ID and password generated during the registration to login into the application. The login details are matched with the existing records, and if they are found correct, the user is allowed further access. 
Both service-staff and User can log in.
* Input: Username and password generated while registering
* Output: Confirmation of credential will allow users to access the website and access the features.

## 3.3.Search Service Module
* User uploads the image of the service he wants to avail. By using the Image Recognitions Algorithms, we predict a service with the help of the uploaded image. We are using some of the basic and limited amounts of services, which can be booked through the portal. To predict a type of service with the help of an uploaded image, we first need to train the model for every type of service that would be provided through the application. To train the model, we will feed a number of images of every service provided in the system. Now when a user will upload an image, the algorithm will match it to images stored for every type of service. The algorithm predicts the closest matched service as the required service for the uploaded photo.
Only users can search for services provided.
* Input: Search Parameter i.e. the image
* Output: The software will intelligently identify the issue, locality and accordingly allocate service staff required to resolve the issue.

## 3.4.Add Booking Module
Only users can add a booking.
* Input: Enter the details of the booking such as phone, address. After that user is prompted for advance payment to book the service. 
* Output: Message of success/failure of the requested booking. If successful a booking number will be generated and given to the user.

## 3.5.Cancel Booking Module
Both service-staff and User can cancel a booking from their end.
* Input: Enter the booking number.
* Output: Confirmation message of the booking.

## 3.6.Manage Booking by Admin
* Reassigning service-staff if cancelled by them. 
* Updating booking details

## 3.7.Payment Module
The payment module is useful for keeping track of payment done in favour of the service requested.
* End-users can pay for the requested service using this module and get a unique transaction ID.
* End-users, service-staff and admin all can view the details of the payment using the transaction ID.

## 3.8 Data Flow Diagram
- ![DFD](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/dataflow-diagram.png)

## 3.9 Deployment Diagram
- ![](https://github.com/CS305-software-Engineering/Service-Request-Application-CS305/blob/main/documentation-assets/deploymentDiagram.png)